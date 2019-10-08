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

