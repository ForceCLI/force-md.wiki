# Examples

Turn off field history tracking for all fields:
```
$ force-md objects fields list -k src/objects/My_Object__c.object  | parallel -P1 force-md objects fields edit -K -f {} src/objects/My_Object.object
```
