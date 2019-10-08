# Example Overview

In this example, I setup a simple Accordion where each Card in Accordion can include any AEM components. The objective is to show how AEM can dynamically include other AEM Components  within the container. 

The process of setting up the dynamic container is very similar to building a simple components, with a few additions where we will do the following:

1. Create a new Exporter for the Accordion
1. Utilize the child components and show that within the Accordion
1. Leverage the ContainerExporter to show the JSON for the dynamic container

## Create a new Exporter for the Accordion
In order for the React Component to be able to render the content, we need an exporter to show the JSON Representation of the child components. We could simply do so by implementing the *ContainerExporter* in our interface

```Java
public interface MyAccordion extends ComponentExporter, ContainerExporter {
}
```

In order to get the children, the following three methods are implemented:

```Java
@Override
public Map<String, ? extends ComponentExporter> getExportedItems() {
	if (childComponents == null) {
		childComponents = getItemModels(request, ComponentExporter.class);
	}

	return childComponents;
}
@Override
public String[] getExportedItemsOrder() {

	Map<String, ? extends ComponentExporter> models = getExportedItems();

	if (models.isEmpty()) {
		return ArrayUtils.EMPTY_STRING_ARRAY;
	}

	return models.keySet().toArray(ArrayUtils.EMPTY_STRING_ARRAY);
}

/**
 * Returns a map (resource name => Sling Model class) of the given 
 * resource children's Sling Models that can be adapted to {@link T}.
 *
 * @param slingRequest The current request.
 * @param modelClass  The Sling Model class to be adapted to.
 * @return Returns a map (resource name => Sling Model class) 
 * of the given resource children's Sling Models that can be adapted to {@link T}.
 */
@Nonnull
private <T> Map<String, T> getItemModels(
		@Nonnull SlingHttpServletRequest slingRequest,
		@Nonnull Class<T> modelClass) {
	Map<String, T> itemWrappers = new LinkedHashMap<>();

	Iterable<Resource> iterable = slingModelFilter.filterChildResources(
			request.getResource().getChildren());

	if (iterable == null) {
		return itemWrappers;
	}

	for (final Resource child : iterable) {
		itemWrappers.put(child.getName(), modelFactory.getModelFromWrappedRequest(
				slingRequest, child, modelClass));
	}

	return  itemWrappers;
}
```

Implementing the exporter will give us the following JSON for the Accordion with two text components:

```JSON
"myaccordion": {
    ":items": {
        "text": {
            "text": "<p>Accordion 1</p>\r\n",
            "richText": true,
            ":type": "wknd-events/components/content/text"
        },
        "text_2061044219": {
            "text": "<p>Accordion 2</p>\r\n",
            "richText": true,
            ":type": "wknd-events/components/content/text"
        }
    },
    ":itemsOrder": [
        "text",
        "text_2061044219"
    ],
    ":type": "wknd-events/components/content/myaccordion"
}
```
## Creating the React Component

Under the react-app/src/components, we will add myaccordion/MyAccordion.js. This class will extend ResponsiveGrid from AEM @adobe/cq-react-editable-components so that it will have the necessary variables for the child components in array super.childComponents. We can think each member of the super.childComponents as the component that the author added in the Authoring Environment. 

For the Accordion, the render can iterate each of the array and put it in the React Bootstrap elements:

```Typescript
for (const [index, value] of super.childComponents.entries()) {
    // each of the super.childComponents are enclosed in a div, therefore
    // we can always put them in whatever position we want
    items.push(   
        <Card>
            <Card.Header>
                <Accordion.Toggle as={Button} variant="link" eventKey="0">
                    Click me! {index+1}
                    </Accordion.Toggle>
                </Card.Header>
                    <Accordion.Collapse eventKey="0">
                    <Card.Body>
                         {super.childComponents[index]}
                    </Card.Body>
            </Accordion.Collapse>
        </Card> 
    ) ;
}  
```
We can always think of each member of the super.childComponents as a Div (which is currently how AEM will render each one of them) and therefore provides us a mechanic to lay them out as necessary. As always, don't forget to add the Component in MappedComponent.js

```
require('./page/Page');
require('./text/Text');
require('./image/Image');
require('./list/List');
require('./alert/AEMAlert');
require('./myaccordion/MyAccordion');
```

