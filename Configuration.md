* [Transformation configuration](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#transformation-configuration-map) - Primary transformation configuration.
* [Conditional cases](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#conditional-cases) - Conditional cases, checked before transformation.
* [Control field configuration](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#control-field-configuration) - Configuration of control fields 007&008.
* [Standard fields](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#standard-fields) - Standard fields pushed directly to all MARC-records.
* [Order map](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#order-map) - If MARC tags subfields are suppose to be in specific order.

# Transformation configuration map
Primary transformation configuration consists of **key-value** pairs in `confMap`-map in config.js. **Key** corresponds to DC-objects _DC-path_ while **value** is configuration object of how DC-objects _value_ should be handled when transforming it to MARC. Example of **key-value** pair below:

```
[
  'dc.identifier.urn',
  {
    label: 'URN-tunnus',
    marcTag: '856',
    marcSub: 'u',
    ind1: '4',
    ind2: '0',
    prefix: 'http://urn.fi/',
    presetFields: [{
      sub: 'y',
      value: 'Linkki verkkoaineistoon'
    }],
    secondary: [{
      marcTag: '024',
      marcSub: 'a',
      unique: false,
      ind1: '7',
      ind2: '',
      presetFields: [{
        sub: '2',
        value: 'urn'
      }]
    }]
  }
]
```

## Key
**Key** is _DC-path_ (_path_ here on) combined from DC-objects _schema_, _element_ and _qualifier_ -fields.

```
{
  "$": {
    "schema": "dc",
    "element": "identifier",
    "qualifier": "urn",
    "language": "-",
    "value": "URN:ISBN:111-222-33-4444-5"
  }
}
```

In above object valid _path_ would be `dc.identifier.urn`. This is used to identify correct configuration object from configuration map to handle objects _value_-field, here `URN:ISBN:111-222-33-4444-5`.

While data is provided by API DC-objects format is dictated by DC datas XML to JSON transformation done in [Publication Archieve Harvester](https://github.com/NatLibFi/melinda-record-import-harvester-publication-archives/). 

## Value
As in first code quote example from **key-value** pair, corresponding configuration object, **value**, for _path_ `dc.identifier.urn` is:

```
{
  label: 'URN-tunnus',
  marcTag: '856',
  marcSub: 'u',
  ind1: '4',
  ind2: '0',
  prefix: 'http://urn.fi/',
  presetFields: [{
    sub: 'y',
    value: 'Linkki verkkoaineistoon'
  }],
  secondary: [{
    marcTag: '024',
    marcSub: 'a',
    unique: false,
    ind1: '7',
    ind2: '',
    presetFields: [{
      sub: '2',
      value: 'urn'
    }]
  }]
}
```
As stated, this information is used to handle DC-objects _value_-field, `URN:ISBN:111-222-33-4444-5` in object quoted in [Key](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#key)-paragraph. How this works is explained in next paragraph [Mapping example](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#mapping-example) and details of configuration fields are detailed in paragraph [Configuration fields](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#configuration-fields).

## Mapping example
Example DC-object in [Key](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#key)-paragraph corresponds to configuration object in [Value](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#Value)-paragraph. In the end DC-objects _value_-field `URN:ISBN:111-222-33-4444-5` is mapped to two MARC fields:
1. Primary configuration field results:
````
{
  "tag": "856",
  "ind1": "4",
  "ind2": "0",
  "subfields": [{
    "code": "u",
    "value": "http://urn.fi/URN:ISBN:111-222-33-4444-5"
  },{
    "code": "y",
    "value": "Linkki verkkoaineistoon"
  }]
}
````
2. First (and only) secondary arrays configuration object results:
```
{
  "tag": "024",
  "ind1": "7",
  "ind2": " ",
  "subfields": [{
    "code": "a",
    "value": "URN:ISBN:111-222-33-4444-5"
  },{
    "code": "2",
    "value": "urn"
  }]
}
```
These fields are in JSON-format by [marc-record-js](https://github.com/NatLibFi/marc-record-js) and this module does not handle transforming records to any other format as internal systems handle these records as JSON. 

## Configuration fields
Configuration object is single **value** in configuration maps **key-value** pairs. Here is every possible fields that can be used in configuration object.
### Normal configuration fields
* **label** - _String_ - label for for configuration object for documentation, ignored in code.
* **marcTag** - _String_ - specifies what is the primary MARC tag where _value_ is mapped.
* **marcSecondaryTags** - _Array of Strings_ - generate exact copy of mapped field with primary configuration but with specified tag. ([details](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#marcsecondarytags))
* **marcSub** - _Char_ - specifies primary MARC subfield under tag where _value_ is mapped.
* **marcIf** - _String enumeration_ - special case that is in some way handled in code. ([details](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#marcif))
* **ind1** & **ind2** - _Char_ - indicators for marcTag.
* **unique** - _Boolean_ - if multiple _values_ are mapped to single marcTag (true) or to individual marcTags (false). ([details](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#unique))
* **prefix** - _String_ - possible prefix to _value_.
* **suffix** - _String_ - possible suffix to _value_.
* **regexRemove** - _Regex_ - Regex rule of what is to be removed from value

* **presetFields** - _Array of Objects_ - possibly preset subfields as objects with following fields: ([details](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#presetfields))
  * **sub** - _String_ - name of subfield.
  * **value** - _String_ - preset value of subfield.
* **secondary** - _Array of Objects_ - possible other MARC-configuration-objects. These objects can have any of configuration fields mentioned above and _value_ is mapped same way as in primary object. ([details](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#secondary))

### Special configuration fields
Following fields are used in some _marcIf_ special cases and do not effect functionality if corresponding _marcIf_ rule is not present. Following paragraphs details _marcIf_ cases.
* **marcIfConfig** - _Object_ - normal configuration object that can have any combination of normal configuration fields. This is used if _marcIf_ rule [rest](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#rest) OR [ysaPresent](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#ysapresent) are fulfilled.
* **marcReplace** - _Object_ - configuration object to replace phrase from _value_.
  * **phrase** - _String_ - what phrase is searched from _value_, _value_ must be exact match.
  * **replace** - _String_ - what is replace phrase.
  * **removePresetIfNotMatch** - _Boolean_ - if phrase is not found, are preset values removed.

### Details about complex fields
#### marcIf
_String_ enumeration of special case that has to be handled by code. Possible enumerations are in configuration file:
```
{
  onTaso: 'onTaso',
  rest: 'rest',
  issued: 'issued',
  replace: 'replace',
  langField: 'langField',
  ysaPresent: 'ysaPresent'
}
```
***
##### onTaso
Abbreviation from "Opinnäytetyön Taso". Fields having this _marcIf_ case are stored to _onTaso_ array in code and are used to parse MARC-field 502 in function `generateOnTaso()`. If configuration objects has marcTag, normal MARC-field is also generated.

##### rest
First DC-object with primary configuration, rest with _marcIfConfig_ configuration. This is done by checking each found DC-object compared to existing MARC-fields: if there is already MARC-field corresponding to primary configurations marcTag use _marcIfConfig_ configuration. If not, generate MARC-field with primary configuration. Example of this configuration:
```
'dc.contributor.author',
{
  label: 'Tekijä',
  marcTag: '100',
  marcSub: 'a',
  marcIf: enums.rest,
  ind1: '1',
  ind2: '',
  suffix: ',',
  presetFields: [{
    sub: 'e',
    value: 'kirjoittaja.'
  }],
  marcIfConfig: {
    marcTag: '700',
    marcSub: 'a',
    unique: false,
    ind1: '1',
    ind2: '',
    suffix: ',',
    presetFields: [{
      sub: 'e',
      value: 'kirjoittaja.'
    }]
  }
}
```
##### issued
If this rule is set, first four characters of _value_ are saved for usage in _issued_-variable. This is because issued timestamp can be in ISO 8601 -format and system only cares about year. Saved variable is used in _onTaso_ generation. Handled otherwise normally.

##### replace
Checks if DC-fields _value_ matches replace phrase specified in configuration objects `marcReplace.phrase`, if it does, replace it with `marcReplace.replace`. `marcReplace.removePresetIfNotMatch` allows to remove ([preset fields](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#presetfields)) if necessary. In `dc.rights.accesslevel` configuration these preset fields are used to append MARC-object with subfields if replace phrase is found and if not these presets have to be removed.

```
'dc.rights.accesslevel',
{
  label: '',
  marcTag: '506',
  marcIf: enums.replace,
  marcReplace: {
    phrase: 'openAccess',
    replace: 'Aineisto on vapaasti saatavissa.',
    removePresetIfNotMatch: true
  },
  marcSub: 'a',
  ind1: '0',
  ind2: '',
  presetFields: [{
    sub: 'f',
    value: 'Unrestricted online access'
  }, {
    sub: '2',
    value: 'star'
  }]
}
```

##### langField
In DC language fields are two characters long, but MARC language code are suppose to be three characters long. This transformation is done with [NPM lang -package](https://www.npmjs.com/package/langs). If length is not two characters default to original, this will possibly break leader field parsing. Handled otherwise normally.

##### ysaPresent
If _ysaPresent_ variable is set to `true` when this field is handled _marcIfConfig_ configuration is used. Otherwise use primary configuration. _ysaPresent_ should be checked before primary run by marking it to [conditional cases](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#conditional-cases). This checks if corresponding field is present in DC-record being transformed, field should be `'dc.subject.ysa'`. More in conditional cases](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#conditional-cases)-paragraph.

***

#### marcSecondaryTags
_Array_ - allows to make multiple copies of DC-field with primary configurations to different marcTags. This is not really that useful as every MARC-field likely has different indicators and subfields. For the moment this is used to trigger hard-coded functionality to handle control fields.

#### unique
_Boolean_ - if set `true` all DC-fields with same _path_ append single (unique) MARC-field, if not set or `false` generate MARC-field for each DC-field.

|| `Unique === false`  || `Unique === true` ||
| ------------- | ------------- | ------------- | ------------- | ------------- |
|| **DC**  | **MARC** | **DC**| **MARC** |
| Simplified case | {a}, {b}, {c} | {a}, {b}, {c}  | {a}, {b}, {c} | {a, b, c}|
| Full syntax | `{`<br>`. "$": {`<br>`. . "schema": "dc",`<br>`. . "element": "contributor",`<br>`. . "qualifier": "editor",`<br>`. . "language": "none",`<br>`. . "value": "Mieto, J."`<br>`. }`<br>`},{`<br>`. "$": {`<br>`. . "schema": "dc",`<br>`. . "element": "contributor",`<br>`. . "qualifier": "editor",`<br>`. . "language": "none",`<br>`. . "value": "Huilla, T."`<br>`. }`<br>`}` | `{`<br>`. "tag": "700",`<br>`. "ind1": "1",`<br>`. "ind2": " ",`<br>`. "subfields": [{`<br>`. . "code": "a",`<br>`. . "value": "Mieto J."`<br>`. },{`<br>`. . "code": "e",`<br>`. . "value": "toimittaja."`<br>`. }]`<br>`},{`<br>`. "tag": "700",`<br>`. "ind1": "1",`<br>`. "ind2": " ",`<br>`. "subfields": [{`<br>`. . "code": "a",`<br>`. . "value": "Huilla, T."`<br>`. },{`<br>`. . "code": "e",`<br>`. . "value": "toimittaja."`<br>`. }]`<br>`}` | `{`<br>`. "$":{`<br>`. . "schema": "dc"`,<br>`. . "element": "publisher",`<br>`. . "qualifier": "place",`<br>`. . "language": "-",` <br>`. . "value": "Tampere"`<br>`. }`<br>`},` <br>... <br>`{`<br>`. "$":{`<br>`. . "schema": "dc"`,<br>`. . "element": "publisher",`<br>`. . "qualifier": "issued",`<br>`. . "language": "-",` <br>`. . "value": "2017"`<br>`. }`<br>`}`|`{`<br>`. "tag": "264",`<br>`. "ind1": " ",`<br>`. "ind2": "1",`<br>`. "subfields": [{`<br>`. . "code": "a",`<br>`. . "value": "Tampere:"`<br>`. },{`<br>`. . "code": "b",`<br>`. . "value": "Tampere University Press,"`<br>`. },{`<br>`. . "code": "c",`<br>`. . "value": "2017."`<br>`. }]`<br>`}`|

#### presetFields
_Array of Objects_ - possibly preset subfields (0->n) as objects containing subfield names and values.
```
[{
  sub: 'f',
  value: 'Unrestricted online access'
}, {
  sub: '2',
  value: 'star'
}]
```
These are automatically added to generated MARC object. Only exception to this is  when `marcIf === enums.replace` and `conf.marcReplace.removePresetIfNotMatch === true`, in this case [presetFields](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#presetfields) array is removed, this is explained at [replace](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#replace)-paragraph.

#### secondary
_Array of Objects_ - possible other MARC-configuration-objects. These objects can have configuration fields like normal configurations. There can be 0->n objects in this array.

```
{
  label: 'Julkaisun DOI-tunnus',
  marcTag: '856',
  marcSub: 'u',
  ind1: '4',
  ind2: '0',
  secondary: [{
    marcTag: '024',
    marcSub: 'a',
    ind1: '7',
    ind2: '',
    presetFields: [{
      sub: '2',
      value: 'doi'
    }]
  }]
}
```

# Conditional cases
Conditional cases are prechecked before actual transformation. Cases are defined in _conditionalCases_ map as **key-value** pairs in config.js -file. Like in [transformation configuration map](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#transformation-configuration-map) **key** is _path_ and **value** is configuration object. 

Functionality is almost exact copy of [transformation configuration](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#transformation-configuration-map), refer to its documentation about [Key](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#key)&[Value](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#value)-paragraphs if needed. Following chapter [Conditional configuration fields](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#conditional-configuration-fields) details how configuration fields are suppose to be used.

```
export const conditionalCases = new Map([
  [
    'dc.identifier.urn',
    {
      ignore: ['dc.identifier.url', 'dc.identifier.uri']
    }
  ],
  [
    'dc.subject.ysa',
    {
      ysaPresent: true
    }
  ],
  [
    'dc.type.ontasot',
    {
      set008Strc: {
        indObj: 4,
        indStr: 7,
        to: 'm'
      }
    }
  ]
]);
```
## Conditional configuration fields
There are three current options conditional cases. These can be set for any _path_ and any number of these can be present in any **key-value** pairs *value*.

### ignore
If **key-value** pairs **key** _path_ (`dc.identifier.urn` in example) is detected, fields set in `ignore`-array are set to be ignored in actual transformation. 

### ysaPresent
If **key-value** pairs **key** _path_ (`dc.subject.ysa` in example) is detected, variable `ysaPresent` in code is set to `ysaPresent` _Boolean_ value from configuration. This is simple boolean set, so last detection (should only be one in configuration) takes effect.

### set008Strc
If **key-value** pairs **key** _path_ (`dc.type.ontasot` in example) is detected, `control008Strc`-array detailed in paragraph '[control field 008](https://github.com/NatLibFi/melinda-record-import-transformer-publication-archives/wiki/_new#control-field-008)' is modified.
* **indObj** - _Int_ - what object from `control008Strc`-array is modified
* **indStr** - _Int_ - index of character from `control008Strc[indObj].value` variable being modified
* **to** - _Char_ - what is input character for modification

These configurations are validated so that configuration does not result out-of-bounds errors.

# Control field configuration
Control&Leader fields can be configurated in config.js file.

## Leader field
Leader field is set directly from varible. Every character is consequential, so modify with care.

`export const ldr = '01704nam a  002653i   00';`

## Control field 007
Control field `007` is trivial, it is pushed directly to MARC. Every character is consequential, so modify with care.

```
export const control007 = {
  tag: '007',
  value: 'cr |||||||||||'
};
```

## Control field 008
`generateRecord()` detects if handled marcTag is set to `008` and then calls `modifyControlField()`, this compares field to `control008Strc` (below) from configuration file config.js. Then function checks if any `control008Strc`-arrays object _from_ field matches _path_ of handled field and sets objects _value_ to match `value` of handled field.

```
export const control008Strc = [{
  start: 1,
  end: 7,
  value: '000000s'
}, {
  start: 8,
  end: 11,
  value: null,
  from: 'dc.date.issued'
}, {
  start: 12,
  end: 15,
  value: '    '
}, {
  start: 16,
  end: 17,
  value: 'fi',
  from: 'dc.publisher.country'
}, {
  start: 18,
  end: 35,
  value: ' |||||o|||||||| ||'
}, {
  start: 36,
  end: 38,
  value: 'und',
  from: 'dc.language.iso'
}, {
  start: 39,
  to: 40,
  value: '  '
}];
```
This functionality can be configurated by adding/replacing/removing `from` fields value with other _path_'s. There is no sanity checking for checking field lengths (every character is consequential) or syntax so this is not recommended without code changes or detailed knowledge of DC-fields.

# Standard fields
DC-MARC transformation requires some standard fields to mark MARC-record to be electronical&online material. These are set in `standardFields`-variable quoted below. (shortened) Any field present in this array is pushed directly to all MARC-records. These are not validated, but MARC will reject any invalid fields.

```
export const standardFields = [{
  tag: '336',
  ind1: '',
  ind2: '',
  subfields: [{
    code: 'a',
    value: 'teksti'
  }, {
    code: 'b',
    value: 'txt'
  }, {
    code: '2',
    value: 'rdacontent'
  }]
}, {
  tag: '337',
  ...
}, {
  tag: '338',
  ...
}];
```

# Order map
Some MARC-fields should be in specific order, adding subfield tag to as **key** to this map and subfield order to **values** `order`-array (example below) will force this.
```
export const orderMap = new Map([
  [
    '264',
    {
      order: ['6', '8', '3', 'a', 'b', 'c', '9']
    }
  ],
  [
    '490',
    {
      order: ['6', '8', '3', 'a', 'x', 'v', '9']
    }
  ]
]);
```

If subfield is not in array, it is pushed to end.
