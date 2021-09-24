# Module - Aura Component Framework

This module introduces the Lightning Aura Component framework and single-page applications.

## Table of Contents

* [Naming](#naming)
* [Lightning Web Components](#lightning-web-components)
* [Embracing the New Ambience](#embracing-the-new-ambience)
* [The Value of Single-Page Applications](#the-value-of-single-page-applications)
* [Components, Components, and Components](#components-components-and-components)
* [Aura Component Bundles](#aura-component-bundles)
* [Viewing aura components](#viewing-aura-components)
	* [Lightning applications](#lightning-applications)
	* [Component Accessibility Interfaces](#component-accessibility-interfaces)
* [Component Attributes](#component-attributes)
* [Attributes and Attributes](#attributes-and-attributes)
* [Expression Syntax](#expression-syntax)
* [Value Providers](#value-providers)
* [Lightning Component Library](#lightning-component-library)
* [Lightning Data Service](#lightning-data-service)
* [MVCC Revisited](#mvcc-revisited)
	* [The JavaScript Controller and Helper](#the-javascript-controller-and-helper)
* [Apex Controllers](#apex-controllers)
	* [Calling Apex Controller Methods](#calling-apex-controller-methods)
* [Lightning Events](#lightning-events)
* [Component and Application Events](#component-and-application-events)
	* [Creating Custom Events](#creating-custom-events)
* [Firing Events](#firing-events)
	* [Firing Lightning Component Library Events](#firing-lightning-component-library-events)
* [Handling Events](#handling-events)
	* [Handling System Events](#handling-system-events)
* [Forms](#forms)
	* [Record View and Edit Forms](#record-view-and-edit-forms)
	* [<force:recordData>](#force-recorddata)
* [Error Handling in the Aura Component Framework](#error-handling-in-the-aura-component-framework)
* [Security in the Aura Component Framework](#security-in-the-aura-component-framework)
	[Lightning Locker](#lightning-locker)
	[Apex Security](#apex-security)


### Helpful References/Links

* [Lightning Aura Components Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/intro_framework.htm)





* [Component Bundles (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/components_bundle.htm)
* [Component Markup (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/components_markup.htm)
* [Creating  Documentation Content (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/docs_auradoc.htm)
* [Aura Component Bundle Design Resources (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/components_config_for_app_builder_design_files.htm)
* [Create a Custom Renderer (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.224.0.lightning.meta/lightning/js_renderers.htm)
* [Interfaces (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/oo_interfaces.htm)
* [Interfaces (List of Salesforce-Made Interfaces)](https://developer.salesforce.com/docs/component-library/overview/interfaces)
* [Add Aura Components to Any App with Lightning Out (Beta) (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.224.0.lightning.meta/lightning/lightning_out.htm)
* [Salesforce Lightning Design System](https://www.lightningdesignsystem.com/)
* [FAQ (Lightning Design System)](https://www.lightningdesignsystem.com/faq/)
* [Grid (Lightning Design System)](https://www.lightningdesignsystem.com/utilities/grid/)
* [Column Gutters (Grid, Lightning Design System)](https://www.lightningdesignsystem.com/utilities/grid/#Column-Gutters)
* [Alignment (Grid, Lightning Design System)](https://www.lightningdesignsystem.com/utilities/grid/#Alignment)
* [Grid Flow (Grid, Lightning Design System)](https://www.lightningdesignsystem.com/utilities/grid/#Grid-Flow)
* [Column Reordering (Grid, Lightning Design System)](lightningdesignsystem.com/utilities/grid/#Column-Reordering)
* [Icons (Lightning Design System)](https://www.lightningdesignsystem.com/icons/)
* [Icons (Component Blueprint, Lightning Design System)](https://www.lightningdesignsystem.com/components/icons/)
* [Using the Salesforce Lightning Design System in Apps (Lightning Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.206.0.lightning.meta/lightning/apps_slds.htm)
* [Component Attributes (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/components_attributes.htm)
* [Configure Components for Lightning Pages and the Lightning App Builder (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/components_config_for_app_builder.htm#components_config_for_app_builder)
* [Components (Salesforce Developers)](https://developer.salesforce.com/docs/component-library/overview/components)
* [Lightning Data Service (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/data_service.htm)
* [Supported Objects (User Interface API Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.uiapi.meta/uiapi/ui_api_get_started_supported_objects.htm)
* [Record Form (Aura Component, Component Reference, Salesforce Developers)](https://developer.salesforce.com/docs/component-library/bundle/lightning:recordForm/documentation)
* [Calling a Server-Side Action (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/controllers_server_actions_call.htm)
* [$A namespace (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/ref_jsapi_dollarA.htm)
* [Communicating with Events (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/events_intro.htm)
* [Events (Lightning Component Library, Salesforce Developers)](https://developer.salesforce.com/docs/component-library/overview/events)
* [force:recordData (Aura Component, Component Reference, Salesforce Developers)](https://developer.salesforce.com/docs/component-library/bundle/force:recordData/documentation)
* [Console.error() (MDN web docs)](https://developer.mozilla.org/en-US/docs/Web/API/Console/error)
* [What is Lightning Locker? (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/security_code.htm)
* [Strict mode (MDN web docs)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)
* [Returning Errors from an Apex Server-Side Controller (Lightning Aura Components Developer Guide)](https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/controllers_server_apex_custom_errors.htm)

## Single-Page Applications (SPAs)

Throughout this module, we'll be exploring one half of the Lightning Component Framework, a programmatic Salesforce user interface framework designed for making dynamic, responsive single-page applications (SPAs) that can be used by both mobile and desktop users. 


The Lightning Component Framework is made of two programming archetypes: the Lightning Web Component (LWC) and Lightning Aura Component (LAC) models. Both models allow us to create the SPAs we mentioned above, but it's the latter - Lightning Aura components - that will be our primary focus here.

Before we begin working with the framework itself, let's discuss some of the benefits of doing so. Like Visualforce, the programmatic UI framework that we've previously worked with, LAC comes with a large amount of out-of-the-box, standard components that we can use. However, the LAC model has much better performance than Visualforce pages due to its SPA nature.

In fact, SPAs offer many benefits over traditional, multi-page application frameworks such as Visualforce.

Aura components offer many advantages over Visualforce, arguably most importantly, that they, unlike Visualforce pages, were designed for SPAs (which we'll further discuss shortly). The Aura model also promotes code-reusability through use of its components, which are self-contained, reusable units of code. It offers a responsive event-driven architecture using Salesforce's Model-View-Controller-Controller (MVCC; that's two controllers!) design system and is easy to integrate with pages on the Lightning platform. Finally, the framework features many out of the box (oob), pre-built components and allows us to make use of Salesforce styling.

While there are some limitations with Aura components, notably that they can't be rendered as PDFs like Visualforce pages can be, the benefits far outweigh the disadvantages.

But before we begin our exploration, let's discuss SPAs and their value more broadly using multi-page applications (MPAs for your authors lazy fingers), such as those created through the use of Visualforce, as a foil.

## The Value of Single-Page Applications

SPAs offer many benefits over traditional, multi-page applications (such as those created through use of the Visualforce framework). Most importantly, SPAs are designed to work well with mobile devices: they include responsive styling and require fewer server calls. With responsive styling, the page automatically resizes based on the size of the device using it. Rather than components taking up a set _length_ on the screen, they take up a specific _percentage_ of the screen to make for a smooth transition between desktops, mobile devices, and tablets.

Using fewer server calls mitigates any issues that may be caused by a weak or unstable internet connection from a user's mobile device. In order to reduce the amount of server calls, the code returned from a browser includes JavaScript to handle as much user interaction as possible on the client, rather than the server. The JavaScript arrives on the client, renders the initial HTML, and then changes the markup in response to events. Because the page doesn't have to make a server call and wait for the response to edit the markup, the response to an event generally appears more fluid, faster, and native to the user.

However, we must keep in mind the mobile-first principle when writing our SPAs - there's just some logic and processing that phones will not perform quickly or efficiently. In these cases, we make asynchronous calls to the server. We've discussed the differences between synchronicity and asynchronicity in the past, but let's state them again here. Code normally executes synchronously - one line of code must finish executing before the next line runs. For example, if line 247 of program x calls a function, line 248 will not execute until that function has returned. Synchronous execution normally fits our purposes, but it is not ideal if a function takes a long time to execute or if we are making a call to a remote server. When making said server call, time is a factor - we don't want our users to feel as though they are waiting forever for our app to load and therefore believe that the app is slow and was poorly designed.

But we also want to use asynchronicity because there is no guarantee that our call to the server will ever be returned. Perhaps the server crashes before handling our request, a natural disaster destroys the data center holding the server, or a global virus pandemic wipes out the human race. In any of these cases, we would not want the continued and successful execution of our program to be depend on feedback from the server - any surviving users of our app would be waiting indefinitely for data that will never come. Therefore, our asynchronous calls are standalone - our app will make the call and continue execution without waiting for, depending on, or possibly even expecting a response.

There is no hard line to determine when to do processing on the client and when to do it on the server. Obviously, anytime we want to interact with the database, we will have to make a server call - there's no way around that. Any other logic needed should generally be kept on the client in order to ensure robustness, app fluidity, and faster reactions to user input. But if the amount of required processing is so large that the app appears visibly slower to the user, the corresponding logic should be moved from the client-side to the server.



## Components, Components, and Components

We've said that Aura components are self-contained, reusable units of code - these are Aura component bundles. We also said that the framework features many oob, pre-built components. So we now once again encounter the consequences of Salesforce's not-always-the-best naming practices (there are still more on the way later, I know you're excited!). You will frequently see the component bundle referred to as a component, although there is a smaller component file that is itself part of the bundle, i.e. the component contains a component. Further, the pre-built components (e.g. `<lightning:card>`) are called components. Finally, to promote reusability and modularity, component bundles can contain other component bundles. 

To summarize, component (bundles) are made up of many parts, including components (the ones that are a part of the bundle itself), (oob) components, and possibly other, smaller component (bundles). We therefore must be very careful when using the word 'component' - always take context into account and never be afraid to ask for clarification.

## Aura Component Bundles

Aura component bundles can be created through the Developer Console by clicking `File` > `New` > `Lightning Component` or in Visual Studio Code by using the `SFDX: Create Lightning Component` command. The component bundle is returned to the client after the initial server call and is made of up to eight pieces: the component, controller, helper, style, documentation, design, renderer, and SVG (the final seven parts are referred to as "resources"). Let's further explore the component and each resource.

The component file contains our markup, which can be both HTML and some model-specific markup similar to that of Visualforce. It has a `.cmp` file extension and is the only required part of the bundle. See the following code for an example component file.

```aura
<aura:component>
    This is a very basic aura component
</aura:component>
```

Just like the Visualforce framework, Aura has its own opening and closing markup tags (`<aura:component>` instead of `<apex:page>`). As we said earlier, the modularity of the model is achieved through the ability to instantiate components inside of other components. To do this, we use an optionally self-closing tag that takes the form namespace-colon-component name. The default namespace provided to us by the Salesforce platform is the `c` namespace, so this will generally be the namespace we use. To clarify the concept, let's take a look at an example component file named `parentComponent.cmp` (we'll discuss our motivation for instantiating `childComponent` twice shortly):

```aura
<aura:component>
    <c:childComponent/>
    <c:childComponent/>
</aura:component>
```

Before we move on to the resources included in the bundle, let's quickly discuss the concept of composition. Composition is the process of breaking a large component down into multiple smaller, independent components, thus promoting reusability and allowing for modularity. Although we should always practice composition, its place within our development process is a personal choice: we can start off by building a large component and then break it down when it becomes too big or we have implemented our desired functionality, or we can build small, manageable components from the start.

The next parts of the bundle are the controller and helper, JavaScript files for handling events. We cannot name these files (or any resources) independently - the framework automatically appends `Controller.js` and `Helper.js`, respectively, to the file extension-free name of the component file when they are created. The Aura model offers a close binding between the component and controller files (which we will further detail later in this module) so that the component can easily fire and handle any events in its included controller. Because of this close binding, we do not have to declare the name of the JavaScript files in our markup as we have to when writing HTML - the framework is already aware that `childComponentController.js` is the JavaScript file for `childComponent.cmp`.

It is considered a best practice to keep the controller as free of business logic as possible and move all appropriate logic to the helper. This is both to keep the controller short and readable _and_ because the underlying implementation of the Aura model results in increased efficiency when as much logic as possible is in the helper. Consider our `parentComponent.cmp` example and assume that the `childComponent` bundle contains a controller and helper in addition to the markup file. By instantiating two `childComponent` bundles, we cause the framework to instantiate the `.cmp` file and JS controller twice. But the framework only initializes the helper once - the one helper file is used by both `childComponent` bundles - meaning that we don't consume extra memory by duplicating the helper.

Next, we have the style, a `.css` file that has the same name as the extension-free `.cmp` file and contains any custom styling for the component. As we said earlier, one of the benefits of the Aura model is the provided Salesforce-like styling, but we still have the ability to further customize the appearance of our components. Under the hood, the framework applies the `.THIS` class to each of our elements in the `.cmp` file in order to ensure one component's styling does not override another by applying a sort of namespace to our file. For that reason, the `.THIS` class must be included in all selectors in our style resource. Note that we can still apply additional classes to our component elements.

The documentation resource has the same name as the extension-free `.cmp` file with the `.auradoc` extension and it contains HTML markup that provides more targeted information than may be found in, for example, a project-wide repository. However, this is not an excuse to avoid writing documentation for the project as a whole, rather it is another feature driven by the desire for reusability - anyone wanting to use our component for a purpose other than the original project it was written for will only have to reference this bundle-specific documentation to understand its purpose and how it works. This file can contain escaped component code samples by using `<pre>` tags and using the `&lt;` entity code. For further information on how to implement this, see the `Creating Documentation Link` in the `Helpful References/Links` section.

Earlier, we stated that the Aura model makes it easy to include components in pages on the Lightning platform, especially when utilizing Lightning App Builder, and our next resource, the design resource, can assist us in this endeavor. Like the documentation resource, the design file has the same name as the extension-free component file, but with a `.design` extension. We will further discuss this file when we talk about component attributes.

The renderer resource is another JavaScript file and has the extension-free name of the component file with `Renderer.js` appended. This resource is used to create custom rendering for component elements; but it is much easier to handle the `render` event in the controller and helper, so we will not provide further detail for this resource (see the `Create a Custom Renderer` link in the `Helpful References/Links` section if you would like more information).

The last member of the bundle is the SVG file, having the same name as the component, with the `.svg` extension in place of `.cmp`. SVG stands for scalable vector graphics and is used to define a custom icon for a component in the Lightning App Builder's component menu.

See the below image for an example of a bundle with all eight resources in the Developer Console. The panel on the far right indicates which resources are part of the component bundle (because we have a full bundle, all of the parts are blue; non-included parts would have a gray background). You can quickly navigate to/open a desired bundle member by either using the written keyboard shortcuts or clicking on the corresponding part (e.g. we would click `CONTROLLER` in the far right pane to switch to the `exampleComponentController.js` file). Note that you may choose whether to create each resource when making an Aura component in the Developer Console (again, this does not include the `.cmp` file, which is always required). However, if you create your bundle through Visual Studio Code, all resources will automatically be created for you.

<img src="img/component_bundle.png"/>

## Viewing Aura Components

### Lightning Applications

The Developer Console is a great tool for viewing Visualforce pages while they are under development because of the `Preview` button, but it offers no such tool for Aura components. This is intentional: Aura _components_ are meant to be just that - components of a larger puzzle, whether that puzzle is an App or a Lightning page. Additionally, because components are meant to be reusable, Salesforce does not assign them a url like it does for a Visualforce page. This is why the analogous preview button does not exist for components - there is no url to which the button can be linked.

But we still have a way to view components through the Developer Console with the use of a Lightning app, commonly referred to as a harness app. To create a Lightning app, choose `File` > `New` > `Lightning Application` in the Developer Console or use the `SFDX: Create Lightning App` command in Visual Studio Code. Lightning applications have the file extension `.app` and open and close with `<aura:application>` tags. It is a standard practice to name the harness app `harness.app` and reuse the same app across projects because it is only a temporary home for viewing while developing. The harness app is an addressable top-layer component, instantiating all components that you wish to preview. The url assigned to the app takes the following form:

```url
https://<site domain>.lightning.force.com/<namespace>/<appname>
```

The site domain is either the domain assigned to your org by Salesforce or the custom domain you set through `My Domain` (if in a Developer Org). If you are using a Developer Org, your non-custom domain takes the form `na###` (with the pound signs replaced by numbers). If you are using a Trailhead playground, the domain Salesforce assigned to you follows the format `adjective-animal-######-dev-ed` (with the pound signs replaced by alphanumeric characters). As we stated earlier, the default namespace assigned to your org by Salesforce is the `c` namespace. See the below picture for an example url assigned to a harness app in a Trailhead playground.

<img src="img/lightning_app_preview.png"/>

Note that Lightning apps do not have their own design resources, so any custom, application-wide styling should be defined in the top-level component, not the application file itself. To view this preview from the Developer Console, simply click the `Preview` button enclosed in the red rectangle in the below image. Note that if you have already viewed the app in your current console session, `Preview` will be replaced with `Update Preview`.

<p align="center"><img src="img/lightning_app.png"/></p>

Reusing the harness app and naming it `harness.app` are only best practices _if_ the app is not the final home for our component. For most of our use cases when developing Aura components, this will be the case - embedding our components in Lightning Experience will allow us to take advantage of the features of the platform and provide easier navigation for our users. However, there are some cases where we will not embed our products in Lightning Experience, in which case we would want to provide a more descriptive name for the Lightning Application and would have no reason to reuse it. In fact, Salesforce has released a beta feature called Lightning Out, which allows Aura components to be used in non-Salesforce applications that are not hosted on Salesforce servers; see the `Add Aura Components to Any App with Lightning Out (Beta)` link in the `Helpful References/Links` section.

### Component Accessibility Interfaces

We've been talking about our ability to embed Aura components in Lightning pages, but _how_ do we do this? We do it by implementing Salesforce-made interfaces. See the `Interfaces` link in the `Helpful References/Links` section for a full list of available interfaces; we will only highlight some common and important ones here. In order to implement an interface in an Aura component, we specify the `implements` attribute with a list of comma-separated interface names within the opening `<aura:component>` tag. See the code below for an example.

```aura
<aura:component implements="force:appHostable,lightning:availableForFlowActions">
</aura:component>
```

This attribute is only set in the top-level component; e.g., if we have a parent component that contains children components, we only specify the interfaces in the `<aura:component>` tag of the parent component. Additionally, we can only implement interfaces in Lightning _components_ not Lightning _applications_ - the Lightning app is not designed to be used within Salesforce Lightning Experience, it would just add an unnecessary outer layer that serves the same purpose as Lightning Experience itself, i.e. to host the component.

As can be seen from the code, the interface names have the form `namespace:interfaceName`. Let's highlight some particular members of the `lightning`, `flexipage`, and `force` namespaces. The `lightning:availableForFlowActions` and `lightning:availableForFlowScreens` interfaces allow an Aura component to be used as a flow action and in a flow screen, respectively. `flexipage:availableForAllPageTypes` lets us include a component in any type of Lightning page, while the `flexipage:availableForRecordHome` interface only allows use in Lightning record pages (the `force:hasRecordId` interface is a common partner to the latter). A component implementing `force:appHostable` can be used in a custom tab or the Salesforce mobile app (note that custom tabs must be created for both Lightning Experience and the Salesforce app when using this interface). Finally, `force:lightningQuickAction` gives a component the ability to be used as an object-specific or global action.

## Component Attributes

In the `Apex Introduction` module, we said that it would be pretty nice to be able to store values in our code through variables. As expected, we then discovered that Apex has a mechanism for such functionality, and we will now make a similar discovery that the Aura framework has an analgous device: the component attribute, denoted by the `<aura:attribute>` tag. Aura attributes are used to store values within the view (i.e. the component file of the component bundle). Let's take a look at an example attribute tag:

```aura
<aura:attribute name="exampleAtt" type="String" default="This is an example
    string."/>
```

Some things of note: first, we're not in Apex anymore, Toto. Rather, we're in markup - just as we saw in our interface implementations, double quotes are now an available option (we can still use single quotes if we so desire). Second, there are two required attributes for each aura attribute: `name` and `type`. `name` allows us to refer to the value later (through a mechanism that will be discussed shortly), it must start with a letter or underscore, and can only contain alphanumeric characters and underscores. `type` is analogous to the data type of an Apex variable and can take on many values, these include `Boolean`, `Date`, `DateTime`, `Decimal`, `Double`, `Integer`, `Long`, `String`, `Object`, CRM objects (e.g. Account), and collections. Collections are either arrays, lists, sets, or maps. The latter three cannot contain sObjects - if we want to have a collection of, for example, accounts, we must use the array (e.g. `type="Account[]"`).

There are four optional parameters in Aura attributes: `access`, `default`, `required`, and `description`. `access` determines whether the attribute can be referenced outside of the component namespace (the default access value is `public`, meaning that the attribute can be referenced within its namespace, but not by anything external to that namespace). `default` gives a placeholder attribute value that can be overridden. `required` determines if the attribute must have a value (the default is `false`). Finally, `description` holds an explanation of the purpose of the attribute and its use (this attribute should not be necessary in most cases if our code is self-documenting).

Be aware that assigning default values to sObject Aura attributes can be tricky - the format to do so is an object literal with comma-separated name-value pairs that are themselves colon-separated, but each key and value must be in single quotes and you must define the `sObjectType` key, which takes the API name of the sObject. See the below code for an example of a properly declared sObject Aura attribute with a default value.

```aura
<aura:attribute name="testAcc" type="Account" default="{'sObjectType':'Account',
    'Name':'test'}"/>
```

## Attributes and Attributes

Again, we arrive at a place where we must provide clarification about a term because of Salesforce's naming practices. But this has to be the last such section, right? Nope! Salesforce naming conventions - they're the gift that just keeps giving!

Alright, let's get into it: Aura component markup is built on top of HTML markup, so, just as in HTML, any key-value pairs set within a tag are known as "attributes". Component attributes, which we were discussing in the last section, use the same term. To further the confusion, Aura attributes (i.e. component attributes) can be set as a key-value pair when instantiating the component that contains them. For instance, assume that our `exampleAtt` in the previous section was hosted in an Aura component named `childComponent`. We could set the value of `exampleAtt` when instantiating `childComponent` by using the markup `<c:childComponent exampleAtt="Specified when instantiated"/>`.

This form of instantiation is one of three ways we can populate our Aura attributes, the others being through JavaScript and by binding them to input fields. We'll discuss these latter two in the following section, but first a quick note: to introduce some sense of order and clarity to the model, we will refer to the `<aura:attribute>` tag with either the tag itself or as an "Aura attribute" from here on out. However, you should be aware that Trailhead and Salesforce documentation are bound by no such desire to be kind.

## Expression Syntax

In another commonality with the Visualforce framework, the Aura component framework makes use of expression syntax to refer to variables and actions, again with the form `{!value}`. However, the roadways of an Aura component are much busier than those of a Visualforce page, so we utilize value providers within our expressions to provide clarity and direction when performing data binding and action binding. Just like in Visualforce, action binding is the act of using expression syntax in the view to pair controller methods with events. The only change is the kind of controller on the other side of that relationship - in Visualforce, it's an Apex controller, while it's a JS controller in Aura. The definition of data binding in Aura is analogous to, but slightly different from its Visualforce couterpart: data binding in Aura is the process of using expression syntax to wire a value in the component specifically to an `<aura:attribute>`.

## Value Providers

Value providers tell their containing file (either the component file or the JavaScript controller/helper) where to find a variable/method. There are three value providers in the Aura framework: `v`, `c`, and `c`. There's no typos in the previous sentence - there are two different `c` value providers, and they're both distinct from the default `c` namespace (welcome to yet another confusing naming practice!). The format for value providers in expression syntax is as follows: the opening curly brace and exclamation point, then the value provider followed by a dot and the name of the variable, and finally the closing curly brace (e.g. `{!v.exampleAtt}` would refer to our attribute from the `Component Attributes` section).

`v` can be used within both the view and the JavaScript controller/helper; it refers to the Aura attribute in the component with the specified name. When we use `v` in JavaScript, we make use of the `component.get()` and `component.set()` methods. `component.get()` takes the value provider and an Aura attribute name as a parameter, retrieving the value of said attribute. For example, `component.get("v.exampleAtt")` would retrieve the value of `exampleAtt`. `component.set()` takes two parameters: a reference to an element in the view and a new value for said element. We can use this function with Aura attributes by passing the same string literal used in `component.get()` and the new value for the attribute. For example, `component.set("v.exampleAtt", "example")` would set the value of the `exampleAtt` attribute to `"example"`.

The first `c` is only available in the view and refers to actions in the JavaScript controller. This is the close coupling between the controller and component that we spoke of earlier - the circuit is already wired for us, we just have to flip the switch. Because we are within the view, we also use expression syntax with this value provider. So the format is opening curly brace, exaclamation point, value provider, period, method name, and closing curly brace (e.g. `{!c.exampleFunction}` would refer to a function in the JavaScript controller named `exampleFunction`).

The second `c` can only be used in the controller and refers to methods in the Apex controller. Wait, Apex controller? We didn't talk about any Apex in the component bundle. Well, that's because there is no Apex within the component bundle - I'll explain more later. But for now: syntax. We use the `component.get()` methods again because we are within the JavaScript controller, e.g. `component.get("c.myMethod")` refers to an Apex method named `myMethod`.

As you probably assumed, the framework only differentiates between the two `c` providers based on which file they are used in - if you use `c.value` in the view, the model assumes that you are referring to the JavaScript controller because that is the only allowed behavior in the view. Similarly, `c.value` in the JavaScript controller automatically refers to the Apex controller.

## Lightning Component Library

The Lightning Component Framework has a large amount of pre-built components for us to use. These components, such as `<lightning:card>`, `<aura:if>`, `<ltng:require>` and `<lighting:icon>`, are hosted in the Lightning Component Library. The library is available for both Aura components and Lightning web components, which is great because we can use its for common functionality and we don't have to waste our time reinventing the wheel... er writing the wheel when it has already been written?

Anyway, let's talk more specifically about those four components we listed earlier. First is `<lightning:card>` which provides an opaque container surrounding its nested elements. It's useful for visually grouping related information.

`<aura:if>` allows for a sort of control flow within our Aura component. We can use this component to conditionally render markup elements based on a boolean value by specifying the required `isTrue` attribute, which can reference a boolean Aura attribute whose value can be changed by our controller and/or helper.

`<ltng:require>` allows you to load external CSS and JavaScript files that you have uploaded to your org as static resources, by specifying their path in the `styles` or `scripts` parameters, respectively. The expression syntax for referencing a static resource in Aura is similar to the Visualforce counterpart: `{!$Resource.fileName}` will reference a static resource named `fileName` and `{!$Resource.archiveName + 'path/in/archive'}` will reference a static resource in an archived named `archiveName` located at `path/in/archive` within said directory.

Finally, the `<lightning:icon>` component displays the icons available to us the in SLDS library; it takes the `iconName` and `alternativeText` attributes, where we give the name of the icon we want to use and alternative text if the icon cannot be displayed for whatever reason, respectively. See the below component and image for a demonstration of its use.

```aura
<aura:component >
    <div class="slds-grid">
        <div class="slds-col slds-size_1-of-3"/>
        <div class="slds-col slds-size_1-of-3">
            <lightning:icon iconName="action:check" alternativeText="Check"/>
        </div>
    </div>
</aura:component>
```

<p align="center"><img src="img/lightning_icon.png"/></p>

For a complete list of components in the Lightning Component Library, see the `Components` link in the `Helpful References/Links` section; we'll mention more components from the library throughout the remainder of this module when they are topically appropriate.

## Lightning Data Service

    * How do we use it?
    * Record Pages and Record ID

Maybe in an effort to get us to forgive it for the sometimes-poor naming conventions it thrusts upon us in the Aura Component model, Salesforce makes interacting with data in Aura components quite easy through the Lightning Data Service (that's LDS, not SLDS). LDS is analogous to standard controllers in Visualforce - it lets our Aura components access the database in the fastest, most efficient way possible and it doesn't require us to write any non-markup code. Pretty good deal, right?

What makes LDS so efficient? It's designed to reduce any headaches we would normally encounter when following component best practices and building modular, reusable components. If we had a large app with many components that all acted on the same record and didn't use LDS, every one of our components will have to make their own asynchronous calls to Salesforce whenever they want to create, edit, read, or delete anything from the database. Each request takes resources from the client, reducing our app's efficiency. In addition, the more server calls we make, the more we require a strong and constant network connection and the further we stray away from the ideal SPA. Unless we write extra workarounds, we could have conflicting data within different components in our app - one server call may update the record in one component, but if server calls to update the same record in other components are delayed, those components will now display obsolete data.

When we use LDS, the system makes the request for us. It's smart enough to only make one call for the data of any one record - no matter how many components use that record, it will only be instantiated once for our entire app, not once per component. When the LDS call is returned, the service updates all components that hold that record with the new data from the server. Finally, the system caches the record and any updates to it on the client to eliminate network connection headaches - if a user goes offline, LDS will cache the changes locally and update the server when the connection is available again.

There are four LDS components in the Lightning Component Library: `<lightning:recordForm>`, `<lightning:recordViewForm>`, `<lightning:recordEditForm>`, and `<force:recordData>`. In the remainder of this section, we will provide an introduction to `<lightning:recordForm>` (we'll have a more comphrensive discussion about all four later in this module).

`<lightning:recordForm`> can take many parameters, we'll talk about the `fields`, `layoutType`, `columns`, `mode`, `objectApiName`, `recordId`, and `recordtypeId` parameters in particular. `objectApiName` is the only required attribute and it's populated with the API name of the object whose record we're manipulating through LDS. `recordId` holds the Id of the record that we're retrieving if reading or updating data - if we're creating a record, we don't populate this field.

`mode` works with `recordId` in determining the operation we are performing. This parameter can take values of `edit`, `view`, or `readonly`. If we have also populated `recordId`, the default mode is `view` (despite the name, this mode also allows us to edit an existing record). If we have not provided an Id, the default mode is `edit`, which also allows us to create records. The final mode, `readonly`, is a non-editable version of `view`. Our `recordId` and `mode` values cannot conflict - we cannot use `readonly` or `view` if we do not provide an Id.

We can populate either the `fields` or `layoutType` parameters, but we should not use both at the same time. `layoutType` can be either `Full` or `Compact`, which correspond to a record's detail page from its object's page layout and a record's detail page from the object's compact layout, respectively. The page layout used with the `Full` value is either the original, system-created page layout (e.g. the `Broker Layout` made for a custom object named `Broker__c`), the page layout assigned to our org's default record type if we have defined record types, or the page layout assigned to the record type we specify with `recordTypeId`.

If we want a more custom view, we can use `fields`, which takes a comma-separated list of field API names, e.g. `fields="Name,AnnualRevenue"`. The fields will display in the order in which we write them. This is a valuable alternative because larger companies that use Salesforce often have separate developers and administrators, so the developer writing an Aura component may not have the ability to edit an object's page layout or compact layout and thus may have to turn to the `fields` parameter. Additionally, we don't want to build the habit of updating/creating page layouts for an object just to fit a specific use case for a single Aura component.

Moving on, the `recordTypeId` parameter only needs a value if there are multiple record types for the object we're interacting with (and a default record type for our organization has not been set) _or_ if we do not want to use the default record type. Finally, `columns` takes an integer that dictates the number of columns shown in our form.

While this basic component is great for a lot of use cases, there are some shortcomings: we can't prepopulate values for a record's fields or delete records with `<lightning:recordForm>`. Additionally, LDS as a whole has some drawbacks: it isn't available for all objects (only those supported by the User Interface API, check the `Supported Objects` link in the `Helpful References/Links` section) and it only allows us to work with one record per form. If we want to operate outside the bounds of LDS, we will have to write our own Apex in an Apex controller - something we'll detail shortly.

## MVCC Revisited

Earlier, we said that Aura components use an MVCC architecture. This architecture includes both a JavaScript controller _and_ an Apex controller hosted on the client and server, respectively. The model (i.e. the database) is also hosted on the server, while the view (i.e. the component file) is returned to the client in the initial server call. See the below image for a diagram of this design, courtesy of the `Get Started with Aura Components` unit of the `Aura Components Basics` badge on Trailhead.

<p align="center"><img width=35% src="img/mvcc.png"/></p>

## The JavaScript Controller and Helper

    * Controller
        * Action Binding
    * Handler
        * When to use both and how they differ. 

When we initially introduced the JavaScript controller and helper, we said that it's a best practice to keep as much logic as possible in the helper because it's only instantiated once no matter how many times we instantiate the component bundle. We've also seen that the framework provides an easy way of referencing controller functions from the component file. With these ideas in mind, close your eyes and imagine an ideal world: you've written a fantastic Aura component, the controller only contains functions that listen for events, and those functions call helper methods to handle all of the complex logic. Your controller is clean and readable, and your component works like a dream. We'll discuss the event part of our ideal scenario later; for now, let's focus on the form of our JS files. But be mindful that the ideal controller is made only of event handlers that call helper functions to actually perform the logic.

We'll look at some actual code in a bit, I promise, but to broaden the sentiment: the renderer (if we choose to create one) is also instantiated once per component instantiation, so as much of its logic as possible should be in the helper as well. If one JS function in your component bundle is calling another JS function in your component bundle, the method being called _must_ be in the helper file - it's meant to act analogously to a utility class and we will use it as such. That _must_ in the previous sentence really is a _must_ - the framework will not allow you to directly call a JS controller method from another JS controller method. The implementation of the Aura Component model is such that only the system can call controller methods, we only have the ability to call helper methods.

Alright, code time - let's take a look at the default controller the model creates for us:

```javascript
({
    myAction : function(component, event, helper) {}
})
```

And similarly, the default helper:

```javascript
({
    helperMethod : function() {}
})
```

Time to break down some aspects of these scripts. First, they should look familiar because of our recent JavaScript studies - these files are simply object literals containing name-value pairs where the names are of the symbol data type and the values are anonymous functions. Because these files are object literals, their pairs must be comma-separated. If you are attempting to save a JS file in the Developer Console and get some verbose, unclear error, check your commas - you may have forgotten to append one after the end of a function. In fact, this is such a common error that some Salesforce documentation recommends always putting a comma at the end of all name-value pairs, regardless of whether you have a subsequent JS function. Your author thinks this looks a little weird syntactically, but if you wish to implement it, by all means go ahead and do so.

You probably noticed that our function declaration in the helper has a looks different than its controller counterpart, this is because of the way the Aura Component model works. Remember how we said the framework wires our controller and component files together automatically? Whenever we perform action binding, we complete that circuit - any time the specific event occurs, the framework calls the bound method and passes it references to the component file, the event that occurred, and the helper file. Because _we_ (not the system) call helper methods, there's more freedom to define the parameters they take. This is why `helperMethod` in the above code is bound to a function that takes no parameters - not because the function can't take parameters, but because we define those parameters ourselves.

We earlier discussed retrieving and modifying `<aura:attribute>` components in the controller, but you can also access non-Aura attribute elements through use of the `component.find()` method. This function takes a string literal whose value is that of the `aura:id` attribute defined on the element we wish to retrieve. E.g., `component.find("thisId")` will return the HTML element `<div aura:id="thisId">`.

In addition to its primary use, we can also use `component.get()` to retrieve model-specific attributes within elements/components (i.e. the name-value pairs within an opening tag). For example, `component.find("thisId").get("v.title")` would return the value assigned to the `title` of `<lightning:card aura:id="thisId" title="Original"/>`. To retrieve a specific field value of an sObject Aura attribute, we only have to use the get method once, e.g. `component.get("v.testAcc.Name")` will return the name assigned to the record bound in `<aura:attribute type="Account" name="testAcc"/>`.

Lastly, because we always seem to run into fun with naming, let's address something quick before the end of this section: the default controller method created by the framework takes a parameter named `component`. But in a lot of documentation, you will see the same parameter referred to as `cmp`. There is no difference between these two names, you can use either one as long as you are self-consistent in your code - if your method takes a parameter named `component`, reference it with `component`. If it takes the `cmp` parameter, refer to that parameter with `cmp`.

## Apex Controllers

Let's move to the server side and talk about the second controller in the MVCC design. These controllers are Apex classes with at least one method that is `public`, `static`, and has the `@AuraEnabled` annotation. Take, for example, the following Apex controller:

```apex
public class exApexController {
    @AuraEnabled
    public static Integer exMethod(){
        return 3;
    }

    @AuraEnabled
    public static Integer exMethod2(String inputString){
        return 3;
    }
}
```

### Calling Apex Controller Methods

As we discussed when exploring value providers, we reference Apex controller methods through the `c` value provider in the JS controller or helper. But the Apex is on the server-side - it is _not_ part of the component bundle - so how does the system know where to look for the method? It knows because we declare the controller name in the component file using the `controller` keyword, in an analogous way to how we declare a custom controller in Visualforce. For example, to use our `exApexController` class in a component, we would write the following code:

```aura
<aura:component controller="exApexController">
</aura:component>
```

Once we've declared the controller, we can access its methods in our JS as follows:

```javascript
({
    myAction : function(component, event, helper) {
        var method = component.get("c.exMethod2");
        method.setParams({inputString : 'hello'});
        method.setCallback(this, function(response){
            if(response.getState == "SUCCESS"){
                // do some logic
            }

        });
        $A.enqueueAction(method);
    }
})
```

The syntax of the above code is certainly different, but the underlying concepts transfer smoothly from the AJAX we talked about in the `JavaScript` module. Like AJAX, the above code also uses an XMLHttpRequest, the framework just abstracts some of the more repetitive and tedious steps away from us. For example, we don't have to declare the endpoint to which our request is sent because the system knows the url that our Apex class is located at by way of our `controller` declaration in the component.

Because we declare the Apex controller in the component, its methods are referenced through the `component.get()` function. If the method takes parameters (as `exMethod2` in our `exApexController` class does), we use the `setParams` method to assign arguments to those parameters by way of an object literal that holds comma-separated parameter-argument pairs that are themselves colon-separated. Although we did not demonstrate this in the above example, we can use variables previously defined in our function as arguments.

`setCallback` holds our callback function, i.e. the anonymous function that will be executed after our first function (the XMLHttpRequest referenced by `method`) returns; hence the `this` keyword argument. When we receive the server response, we will usually want to check its state through the `getState` property and then execute certain code depending on the state value. In the above code, we check for a `SUCCESS` state which corresponds to an error-free interaction.

Finally, we enqueue the action through the `$A.enqueueAction()` method. This method takes our Apex function reference as an argument and is a part of the `A` namespace that's included in the Aura Component model. It adds our request to a queue to be executed when resources are available and a connection with the server has been established. Once the request has been made and returned, the callback function we set through the `setCallback` method executes.

