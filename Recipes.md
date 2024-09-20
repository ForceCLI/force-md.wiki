Many of these examples use [GNU Parallel](https://www.gnu.org/software/parallel/) to perform many operations.  Some also use the [force cli](https://github.com/forcecli/force).

### Turn off field history tracking for all fields:
```
$ force-md objects fields list -k src/objects/My_Object__c.object  | parallel -P1 force-md objects fields edit -K -f {} src/objects/My_Object.object
```

### Update profiles with new field permissions added in an org:
```
# Create a new temporary package.xml
$ force-md package new /tmp/package.xml
# Add the metadata that need to fetch to the package.xml
$ force-md package add -t CustomObject -n Account /tmp/package.xml
$ force-md package add -t Profile -n '*' /tmp/package.xml
# Retrieve the new metadata to a temporary directory
$ force fetch -x /tmp/package.xml -d new
# Merge the (Account field permissions from) new profiles into the existing profiles
ls src/profiles/* | parallel 'force-md profile merge -s new/profiles/{/} {}'
```

### Update Field-Level Security to Remove Access to All Fields From All Profiles
```
# Create a new temporary package.xml
$ force-md package new /tmp/package.xml
# Add the object and profile metadata that need to fetch to the package.xml
$ force-md package add -t Profile -n '*' /tmp/package.xml
$ force describe -t sobject | grep -Ev '__(ChangeEvent|Share|History)$' | parallel -P1 force-md package add -t CustomObject -n {} /tmp/package.xml
# Retrieve the metadata
$ force fetch -x /tmp/package.xml
# Remove read and edit access from all fields
$ force-md profile field-permissions list src/profiles/* | cut -f1 -d: | sort -u | parallel -P1 'force-md profile field-permissions edit --field {} --no-read --no-edit src/profiles/*'
# Deploy the updated profiles
$ force push src/profiles/*
```

### Delete Inactive Flow Versions
```
$ force-md package new src/destructiveChanges.xml
$ ls src/flows/* | parallel "force query -f json \"SELECT Status, FlowDefinitionView.ApiName, VersionNumber FROM FlowVersionView WHERE FlowDefinitionView.ApiName = '{/.}'\"" \
| jq -r 'select(.Status == "Obsolete") | (.FlowDefinitionView.ApiName + "-" + (.VersionNumber|tostring))' \
| parallel -P1 force-md package add -t Flow -n {} src/destructiveChanges.xml
$ force push -i src/destructiveChanges.xml
```

### Add All Record Types To All Profiles
```
$ force-md objects recordtype list  src/objects/* | parallel -P1 'force-md profile recordtype add -r {} src/profiles/*'
```

### Show DLRS Configuration Details
```
$ force-md custommetadata table -i dlrs__AggregateOperation__c -i dlrs__AggregateResultField__c -i dlrs__ChildObject__c -i dlrs__RelationshipField__c -i dlrs__RelationshipCriteria__c -i dlrs__RelationshipCriteriaFields__c -i dlrs__ParentObject__c -i dlrs__FieldToAggregate__c sfdx/main/default/customMetadata/dlrs__LookupRollupSummary2.*
```