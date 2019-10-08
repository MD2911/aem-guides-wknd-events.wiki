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

