Testscript Extension

## Conditions

* used inside assert
* assert.sourceId references a Bundle
* assert.extension[oncePerType].value is the name of a Resource type (DocumentReference for example)
* assert.label is required

## Processing
Assert is evaluate against each Resource in the Bundle of the specified type. This results in more actions in the TestReport than in the TestScript.  Should only be used in very simple TestScripts.

If the assert.label has the value Assert then the TestReport assert.label(s) will be Assert1, Assert2, ...