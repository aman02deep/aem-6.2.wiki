Welcome to the aem-6.2 wiki!
## Component Dialog looks like:
![My Component Dialog](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/dialog1.png)

This is a simple dialog that contains one dropdown/select box and a checkbox.

This example shows:
1. Show/Hide Tabs on an item select from dropdown.
2. Show/Hide Tab on checkbox select and deselect.

***

 ## 1: Show/Hide Tabs on an item select from dropdown
In this example we have one dropdown with three options in it.
![Dialog dropdown field](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/dialog2.png)

It opens Tab One /Tab Tow or no tab based on selection.
![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/dialog3.png)    ![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/dialog4.png)

## 2: Show/Hide Tab on checkbox select and deselect

In this image you can see two tabs, first open via dropdown and second via checkbox.
![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/dialog5.png)

***

## Dialog structure
complete dialog structure

![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/component1.png)

Dropdown field properties

![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/component2.png)

Checkbox field properties

![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/component3.png)

Tab One layoutConfig

![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/component4.png)

Checkbox Tab layoutConfig

![](https://raw.githubusercontent.com/aman02deep/aem-6.2/master/images/component5.png)
***
### Dialog json
`{"cq:dialog": {
    "jcr:primaryType": "nt:unstructured",
    "jcr:title": "My Component Properties",
    "sling:resourceType": "cq/gui/components/authoring/dialog",
    "content": {
      "jcr:primaryType": "nt:unstructured",
      "sling:resourceType": "granite/ui/components/foundation/container",
      "layout": {
        "jcr:primaryType": "nt:unstructured",
        "type": "nav",
        "sling:resourceType": "granite/ui/components/foundation/layouts/tabs"
      },
      "items": {
        "jcr:primaryType": "nt:unstructured",
        "general": {
          "jcr:primaryType": "nt:unstructured",
          "jcr:title": "Settings",
          "sling:resourceType": "granite/ui/components/foundation/section",
          "layout": {
            "jcr:primaryType": "nt:unstructured",
            "margin": false,
            "sling:resourceType": "granite/ui/components/foundation/layouts/fixedcolumns"
          },
          "items": {
            "jcr:primaryType": "nt:unstructured",
            "column": {
              "jcr:primaryType": "nt:unstructured",
              "sling:resourceType": "granite/ui/components/foundation/container",
              "items": {
                "jcr:primaryType": "nt:unstructured",
                "selectTab": {
                  "jcr:primaryType": "nt:unstructured",
                  "name": "./showTab",
                  "class": "cq-dialog-tab-showhide",
                  "fieldLabel": "Show Tab",
                  "cq-dialog-tab-showhide-target": ".list-option-tab-showhide-target",
                  "sling:resourceType": "granite/ui/components/foundation/form/select",
                  "items": {
                    "jcr:primaryType": "nt:unstructured",
                    "none": {
                      "jcr:primaryType": "nt:unstructured",
                      "text": "No Tab",
                      "value": ""
                    },
                    "tab1": {
                      "jcr:primaryType": "nt:unstructured",
                      "text": "Tab 1",
                      "value": "tab1"
                    },
                    "tab2": {
                      "jcr:primaryType": "nt:unstructured",
                      "text": "Tab 2",
                      "value": "tab2"
                    }
                  }
                },
                "checkBoxTab": {
                  "jcr:primaryType": "nt:unstructured",
                  "name": "./showTab",
                  "text": "Checkbox Tab",
                  "class": "cq-dialog-tab-showhide",
                  "cq-dialog-tab-showhide-target": ".checkbox-tab-showhide-target",
                  "sling:resourceType": "granite/ui/components/foundation/form/checkbox",
                  "fieldDescription": "Open Checkbox tab"
                }
              }
            }
          }
        },
        "tab1": {
          "jcr:primaryType": "nt:unstructured",
          "jcr:title": "Tab One",
          "sling:resourceType": "granite/ui/components/foundation/section",
          "layout": {
            "jcr:primaryType": "nt:unstructured",
            "margin": false,
            "sling:resourceType": "granite/ui/components/foundation/layouts/fixedcolumns"
          },
          "layoutConfig": {
            "jcr:primaryType": "nt:unstructured",
            "class": "hide list-option-tab-showhide-target tab1"
          },
          "items": {
            "jcr:primaryType": "nt:unstructured",
            "column": {
              "jcr:primaryType": "nt:unstructured",
              "sling:resourceType": "granite/ui/components/foundation/container",
              "items": {
                "jcr:primaryType": "nt:unstructured",
                "id": {
                  "jcr:primaryType": "nt:unstructured",
                  "name": "./tab1",
                  "fieldLabel": "Tab One",
                  "sling:resourceType": "granite/ui/components/foundation/form/textfield",
                  "fieldDescription": "Tab One text field"
                }
              }
            }
          }
        },
        "tab2": {
          "jcr:primaryType": "nt:unstructured",
          "jcr:title": "Tab Two",
          "sling:resourceType": "granite/ui/components/foundation/section",
          "layout": {
            "jcr:primaryType": "nt:unstructured",
            "margin": false,
            "sling:resourceType": "granite/ui/components/foundation/layouts/fixedcolumns"
          },
          "layoutConfig": {
            "jcr:primaryType": "nt:unstructured",
            "class": "hide list-option-tab-showhide-target tab2"
          },
          "items": {
            "jcr:primaryType": "nt:unstructured",
            "column": {
              "jcr:primaryType": "nt:unstructured",
              "sling:resourceType": "granite/ui/components/foundation/container",
              "items": {
                "jcr:primaryType": "nt:unstructured",
                "id": {
                  "jcr:primaryType": "nt:unstructured",
                  "name": "./tab2",
                  "fieldLabel": "Tab Two",
                  "sling:resourceType": "granite/ui/components/foundation/form/textfield",
                  "fieldDescription": "Tab Two text field"
                }
              }
            }
          }
        },
        "checkBoxTab": {
          "jcr:primaryType": "nt:unstructured",
          "jcr:title": "Checkbox Tab",
          "sling:resourceType": "granite/ui/components/foundation/section",
          "layout": {
            "jcr:primaryType": "nt:unstructured",
            "margin": false,
            "sling:resourceType": "granite/ui/components/foundation/layouts/fixedcolumns"
          },
          "layoutConfig": {
            "jcr:primaryType": "nt:unstructured",
            "class": "hide checkbox-tab-showhide-target"
          },
          "items": {
            "jcr:primaryType": "nt:unstructured",
            "column": {
              "jcr:primaryType": "nt:unstructured",
              "sling:resourceType": "granite/ui/components/foundation/container",
              "items": {
                "jcr:primaryType": "nt:unstructured",
                "id": {
                  "jcr:primaryType": "nt:unstructured",
                  "name": "./tab2",
                  "fieldLabel": "Tab Two",
                  "sling:resourceType": "granite/ui/components/foundation/form/textfield",
                  "fieldDescription": "Tab Two text field"
                }
              }
            }
          }
        }
      }
    }
  }
}`




