## Idea for form config yaml

```yaml
# follows some of PHP's logic
# https://www.phptutorial.net/php-tutorial/php-not-operator/

title: Prototype Form

fields:
  - id: smoker_checkbox
    label: Smoker?
    type: Checkbox
    mandatoryAlways: true

  - id: cigarettes_per_day
    label: How many cigarettes per day?
    type: Number
    
    # default if not specified, display & optional
    
    # displayCondition - refer to opposite in documentation
    # hiddenCondition
    # optionalCondition
    # mandatoryCondition
    displayCondition: $smoker
    mandatoryCondition: $smoker

  - id: information
    type: StaticText
    displayCondition: $showInformation
    childElements:
      id: info_first_sentence
      value: "{$cigarettes_per_day} cigarettes is {$cigarettes_per_day} too many"

# all ids are automatically turned into references, prepended with $
# or maybe not, maybe have to set id explicitly by calling getValueById()
# functions can have access to fields
additionalReferences:
  $smoker_checkbox:
    functionName: getValueById
    functionInput: [smoker_checkbox]
  $cigarettes_per_day:
    functionName: getValueById
    functionInput: [cigarettes_per_day]
  $smoker:
    functionName: Eq
    functionInput: [$smoker_checkbox, checked]
  $showInformation:
    functionName: anyEmptyStrings
    functionInput: [$cigarettes_per_day]

```