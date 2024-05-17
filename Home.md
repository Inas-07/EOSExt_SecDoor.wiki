## Important note:
The generated template would set `"Prefix"`, `"Postfix"`, `"TextToReplace"` to `null` by default, which is actually an ___invalid___ value.

Please instead copy-paste a template from the following section.

## Template with explanation
```
{
  "MainLevelLayout": 0,
  "Definitions": [
    {
      // door indexer
      "DimensionIndex": "Reality",
      "LayerType": "MainLayer",
      "LocalIndex": "Zone_0", 

      // interaction display text customization
      // receives plain text or localized text ids
      "Prefix": 0,
      "Postfix": 0,
      "TextToReplace": 0,

      // acceptable value: "None", "Style1", "Style2"
      "GlitchMode": "None" 
    }
  ]
}

```