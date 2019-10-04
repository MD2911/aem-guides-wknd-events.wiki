# Example Overview

In this example, we are going to create a simple Alert Component based on React Bootstrap and have it be authored in AEM. In the end will enable the Message to be configurable by the Author. The React Code is an extension from Adobe Component. In order to make the component work we will do the following:
1. Setup to add React Bootstrap
1. Add alert/Alert.js in react-app/src/components
1. Add the new component in MappedComponent.js
1. Add an Exporter
1. Configuring Component in AEM


## Setup to add React Bootstrap
Before we start, we will add bootstrap to the package.json in react-app/package.json. Your dependencies should now look like this one:

```   
    ...
    "react-scripts": "^2.1.8",
    "react-styleguidist": "^9.0.6",
    "bootstrap": "4.3.1",
    "react-bootstrap": "1.0.0-beta.13"
  },...
```

## Add alert/Alert.js in react-app/src/components
The code will look like the following: 
```TypeScript
export default class AEMAlert extends Component {
    render() {
        let innercontent = this.props.alertMessage;
        // use React Bootstrap to display the alert below
        return (
            <Alert variant='info'>
                {innercontent}
            </Alert>   
        );                 
    }
}
```

This code should be straighforwards. The props.alertMessage will be populated from the JSON that will later utilize the Exporter (discussed later). Once the property is obtained, we will use Alert from Bootstrap to render the Component

In order to use the default css, add the Bootstrap css to aem-guides-wknd-events/react-app/src/index.js using the following line:

```
import 'bootstrap/dist/css/bootstrap.min.css';
```

## Add the new component in MappedComponent.js
Maker sure that you also update MappedComponent.js to include the new component so that it will show in the AEM Component selection for the author to use

```
require('./page/Page');
require('./text/Text');
require('./image/Image');
require('./list/List');
require('./alert/Alert');
```

## Add an Exporter

In order for the custom component to interact with the AEM, we need to build an exporter that will emit the AlertMessage per the author configuration. To do so, we need to:

1. Add Alert Interface in com.adobe.aem.guides.wkndevents.core.models
1. Add AlertImpl for the implementation in com.adobe.aem.guides.wkndevents.core.models.impl

If you checkout the code, the Alert Interface is straightforward as we need to only extend the com.adobe.cq.export.json.ComponentExporter to implement it and add the getter for our custom property

```Java
package com.adobe.aem.guides.wkndevents.core.models;
import javax.annotation.Nullable;
import com.adobe.cq.export.json.ComponentExporter;

public interface Alert extends ComponentExporter {
	@Nullable
	public String getAlertMessage();
}
```

The implementation is also straightforward. Most of the implementation is using Sling Annotation, we will just need to override the getter. Should you need to create your own custom component, you could follow the same pattern. Just ensure to map to the right component in:

```Java
static final String RESOURCE_TYPE = "wknd-events/components/content/alert";
```

where it would be later used in 

```Java
@Override
public String getExportedType() {
    return RESOURCE_TYPE;
}
```

## Configuring Component in AEM

In order for the Author to use the component in AEM, we also need to register the component there. To do so, navigate to aem-guides-wknd-events/ui.apps/src/main/content/jcr_root/apps/wknd-events/components and create a new alert folder. In it, we will add .content.xml with the following content:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:sling="http://sling.apache.org/jcr/sling/1.0" 
	xmlns:cq="http://www.day.com/jcr/cq/1.0" xmlns:jcr="http://www.jcp.org/jcr/1.0"
    jcr:primaryType="cq:Component"
    jcr:title="Alert Component"
    componentGroup="WKND Events - Content"/>
```

We also include a custom dialog for the alert message by creating _cq_dialog folder under aem-guides-wknd-events/ui.apps/src/main/content/jcr_root/apps/wknd-events/alert

There you will see .content.xml with the following content:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:sling="http://sling.apache.org/jcr/sling/1.0" 
    xmlns:cq="http://www.day.com/jcr/cq/1.0" 
    xmlns:jcr="http://www.jcp.org/jcr/1.0" xmlns:nt="http://www.jcp.org/jcr/nt/1.0"
    jcr:primaryType="nt:unstructured"
    jcr:title="Alert Custom Dialog"
    sling:resourceType="cq/gui/components/authoring/dialog">
    <content
        jcr:primaryType="nt:unstructured"
        jcr:title="Alert Comp"
        sling:resourceType="granite/ui/components/foundation/container"
        >
        <layout
            jcr:primaryType="nt:unstructured"
            sling:resourceType="granite/ui/components/foundation/layouts/tabs"
            type="nav"/>
        <items jcr:primaryType="nt:unstructured">
            <config
                jcr:primaryType="nt:unstructured"
                jcr:title="Config"
                sling:resourceType="granite/ui/components/foundation/section">
                <layout
                    jcr:primaryType="nt:unstructured"
                    sling:resourceType="granite/ui/components/foundation/layouts/fixedcolumns"/>
                <items jcr:primaryType="nt:unstructured">
                    <columns
                        jcr:primaryType="nt:unstructured"
                        sling:resourceType="granite/ui/components/foundation/container">
                        <items jcr:primaryType="nt:unstructured">
                            <alertMessage
                                jcr:primaryType="nt:unstructured"
                                sling:resourceType="granite/ui/components/foundation/form/textfield"
                                fieldLabel="Alert Message"
                                name="./alertMessage"/>
                        </items>
                    </columns>
                </items>
            </config>
        </items>
    </content>
</jcr:root>
```



