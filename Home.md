# How to implement a small news bundle for sulu

## Requirements

* Sulu-Standard installation

## Create Bundle

Generate first your new bundle:

```
app/console generate:bundle --namespace Example/NewsBundle --bundle-name ExampleNewsBundle
```

For this tutorial we are working with xml format.
The auto registration in kernel and routing doesnt work properly with this command. You can remove the `routing.xml` file and add the bundle to the `AbstactKernel` in the `app` folder of you sulu installation.

# Add Admin class

To register the bundle as a sulu admin module, create a class in the Directory `src/Example/NewsBundle/Admin` called `NewsAdmin` with following content:

```php
// file: Admin/NewAdmin.php

namespace Example\NewsBundle\Admin;

use Sulu\Bundle\AdminBundle\Admin\Admin;
use Sulu\Bundle\AdminBundle\Navigation\Navigation;
use Sulu\Bundle\AdminBundle\Navigation\NavigationItem;

class NewsAdmin extends Admin
{
    public function __construct($title)
    {
        $rootNavigationItem = new NavigationItem($title);

        $this->setNavigation(new Navigation($rootNavigationItem));
    }
}
```

This class initializes an empty navigation which can be filled afterwards with your entries.

Now create a symfony service with a tag named `sulu.admin` to tell sulu that you want to extend the admin.

```xml
// file: Resources/config/services.xml

<service id="example_news.admin" class="Example\NewsBundle\Admin\NewsAdmin">
    <argument>%sulu_admin.name%</argument>

    <tag name="sulu.admin"/>
</service>
```

## Add Navigation entry

Add following code to add a navigation entry into the "Global Content" entry under "Snippets".

```php
// file: Admin/NewAdmin.php

namespace Example\NewsBundle\Admin;

use Sulu\Bundle\AdminBundle\Admin\Admin;
use Sulu\Bundle\AdminBundle\Navigation\Navigation;
use Sulu\Bundle\AdminBundle\Navigation\NavigationItem;

class NewsAdmin extends Admin
{
    public function __construct($title)
    {
        $rootNavigationItem = new NavigationItem($title);

        $section = new NavigationItem('navigation.webspaces');

        $global = new NavigationItem('navigation.global-content');
        $section->addChild($global);

        $news = new NavigationItem('navigation.news');
        $news->setAction('news');
        $global->addChild($news);

        $rootNavigationItem->addChild($section);

        $this->setNavigation(new Navigation($rootNavigationItem));
    }
}
```

You have to build the complete structure of the navigation which you want to extend. in this example  the "root" > "navigation.webspaces" > "navigation.global-content" > "navigation.news".

In the news item you configure your frontend action (route). you will use this route to extend the interface.

In the same step we create the needed javascript files. Therefor you have to tell the admin, that you want to add also javascript files. Do do that add the function `getJsBundleName` and return there `examplenews` this name should follow the standard of symfony where the public files will be placed under `web/bundles/<bundlename>`.

```php
    public function getJsBundleName()
    {
        return 'examplenews';
    }
```

The entry-point for sulu is the file `Resources/public/js/main.js`. This file configures routes, pathes and component directories for the bundle.

The following content initializes basic require pathes, the component directory and our route which we have configured in the navigation.

```js
// file: Resources/public/js/main.js

require.config({
    paths: {
        examplenews: '../../examplenews/js',
        examplenewscss: '../../examplenews/css'
    }
});

define(function() {
    return {

        name: "Example New Bundle",

        initialize: function(app) {

            'use strict';

            app.components.addSource('examplenews', '/bundles/examplenews/js/components');

            app.sandbox.mvc.routes.push({
                route: 'news',
                callback: function() {
                    return '<p>Hello awesome sulu world!</p>'
                }
            });
        }
    };
});
```

After clearing the cache and install the assets you should be able to click on the navigation item and see the content "Hello awesome sulu world!"

```
app/console cache:clear && app/console assets:install --symlink --relative
```

## Create API-Endpoint

To work with entities in the frontend of the admin, we have to define a news-endpoint in the API of sulu. Therefor we are gona create a RestController, NewsManager and the DoctrineEntity.

First the DoctrineEntity we are using a very small Entity which only contains a teaser, a desription and a title. In this tutorial we use XML to define the Doctrine-Mapping.

```xml
// file: Resources/config/doctrine/NewsItem.orm.xml

<?xml version="1.0" encoding="utf-8"?>
<doctrine-mapping xmlns="http://doctrine-project.org/schemas/orm/doctrine-mapping"
                  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                  xsi:schemaLocation="http://doctrine-project.org/schemas/orm/doctrine-mapping http://doctrine-project.org/schemas/orm/doctrine-mapping.xsd">
    <entity name="Example\NewsBundle\Entity\NewsItem">
        <id name="id" type="integer" column="id">
            <generator strategy="AUTO"/>
        </id>
        <field name="title" type="string" column="title" length="255"/>
        <field name="teaser" type="string" column="teaser" length="255"/>
        <field name="description" type="text" column="description"/>
    </entity>
</doctrine-mapping>
```
To generate the php-class use the command:

```
app/console doctrine:generate:entities ExampleNewsBundle
```

Now we can define the NewsManager. This service containes all the code to create, read, update or delete NewsItems. For this example its a very easy php-class.

```
// file: News/NewsManager.php

namespace Example\NewsBundle\News;

use Doctrine\ORM\EntityManagerInterface;
use Example\NewsBundle\Entity\NewsItem;

class NewsManager
{
    /**
     * @var EntityManagerInterface
     */
    private $entityManager;

    public function __construct(EntityManagerInterface $entityManager)
    {
        $this->entityManager = $entityManager;
    }

    /**
     * Creates a new news-item and set the data which are passed.
     *
     * @param array $data mandatory: title; optional: teaser, description
     *
     * @return NewsItem
     */
    public function create(array $data)
    {
        $entity = new NewsItem();

        $entity->setTitle($data['title']);
        $entity->setTeaser($this->getValue($data, 'teaser'));
        $entity->setDescription($this->getValue($data, 'description'));

        $this->entityManager->persist($entity);
        $this->entityManager->flush();

        return $entity;
    }

    /**
     * Returns news-item with given id.
     *
     * @param int $id
     *
     * @return NewsItem
     */
    public function read($id)
    {
        return $this->entityManager->find(NewsItem::class, $id);
    }

    /**
     * Returns all news-items.
     *
     * @return NewsItem[]
     */
    public function readAll()
    {
        return $this->entityManager->getRepository(NewsItem::class)->findAll();
    }

    /**
     * Update the news-item with given id.
     *
     * @param int $id
     * @param array $data
     *
     * @return NewsItem
     */
    public function update($id, array $data)
    {
        $entity = $this->read($id);

        $entity->setTitle($data['title']);
        $entity->setTeaser($this->getValue($data, 'teaser'));
        $entity->setDescription($this->getValue($data, 'description'));

        $this->entityManager->flush();

        return $entity;
    }

    /**
     * Delete the news-item with given id.
     *
     * @param int $id
     */
    public function delete($id)
    {
        $this->entityManager->remove($this->read($id));
    }

    /**
     * Returns property of given data array.
     * If the key not exists default value will be returned.
     *
     * @param array $data
     * @param string $property
     * @param mixed $default
     *
     * @return mixed
     */
    private function getValue(array $data, $property, $default = '')
    {
        return array_key_exists($property, $data) ? $data[$property] : $default;
    }
}
```

```xml
// file: Resources/config/services.xml

<service id="example_news.manager" class="Example\NewsBundle\News\NewsManager">
    <argument type="service" id="doctrine.orm.entity_manager"/>
</service>
```

We could also write this code into the controller directly, but when we split the code into an own class we can follow the "Single responsibility principle". This class is responsible for the CRUD operations for the news-items and the controller is responsible for the RestEndpoint. If we want to write for example a `example:news:create` command we can use the same code and do not have to copy the code from the controller.

In the controller we are currently only define the route for POST (create) and PUT (update). To generate this routes we use the FosRestBundle. This Bundle uses the action-names to generate the correct symfony routes and handles the serialization of the response.

```php
// file: Controller/NewsController.php

namespace Example\NewsBundle\Controller;

use Example\NewsBundle\News\NewsManager;
use Sulu\Component\Rest\RestController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;

class NewsController extends RestController
{
    /**
     * Create a new news-item and returns it.
     *
     * @param Request $request
     *
     * @return Response
     */
    public function postNewsAction(Request $request)
    {
        return $this->handleView(
            $this->view(
                $this->getManager()->create($request->request->all())
            )
        );
    }

    /**
     * Update a news-item with given id and returns it.
     *
     * @param Request $request
     *
     * @return Response
     */
    public function putNewsAction($id, Request $request)
    {
        return $this->handleView(
            $this->view(
                $this->getManager()->update($id, $request->request->all())
            )
        );
    }

    /**
     * Returns service for news-items.
     *
     * @return NewsManager
     */
    private function getManager()
    {
        return $this->get('example_news.manager');
    }
}

```

```xml
// file: Resources/config/routing_api.xml

<?xml version="1.0" encoding="UTF-8" ?>

<routes xmlns="http://friendsofsymfony.github.com/schema/rest"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://friendsofsymfony.github.com/schema/rest https://raw.github.com/FriendsOfSymfony/FOSRestBundle/master/Resources/config/schema/routing/rest_routing-1.0.xsd">
    <import id="news" resource="Example\NewsBundle\Controller\NewsController" type="rest"/>
</routes>
```

Now you only have to register the routing.xml file in the config file `app/config/admin/routing.xml` with the type `rest`.

After this part we have a working small API. for this tutorial we deliberately forget validation and exception handling to avoid that this tutorial will be to big.