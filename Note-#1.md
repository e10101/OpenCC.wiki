## Questions

1. What is `ocd2`?
2. What is `MaxMatchSegmentation`?
3. What is `Conversion`?
4. What is `ConversionChain`?
5. What is `Converter`?

### 3. What is `Conversion`?

It converts strings or segments with dictionaries.

```cpp
std::string Conversion::Convert(const char* phrase) const {
  std::ostringstream buffer;
  for (const char* pstr = phrase; *pstr != '\0';) {
    Optional<const DictEntry*> matched = dict->MatchPrefix(pstr);
    size_t matchedLength;
    if (matched.IsNull()) {
      matchedLength = UTF8Util::NextCharLength(pstr);
      buffer << UTF8Util::FromSubstr(pstr, matchedLength);
    } else {
      matchedLength = matched.Get()->KeyLength();
      buffer << matched.Get()->GetDefault();
    }
    pstr += matchedLength;
  }
  return buffer.str();
}
```

### 4. What is `ConversionChain`?

It converts segments with a chain.

```cpp
SegmentsPtr ConversionChain::Convert(const SegmentsPtr& input) const {
  SegmentsPtr output = input;
  for (auto conversion : conversions) {
    output = conversion->Convert(output);
  }
  return output;
}
```

### 5. What is `Converter`?

The `Converter` is defined with `name`, `segmentation` and `chain` (Conversation Chain). And it converts text with segment and conversation chain.

```cpp
std::string Converter::Convert(const std::string& text) const {
  const SegmentsPtr& segments = segmentation->Segment(text);
  const SegmentsPtr& converted = conversionChain->Convert(segments);
  return converted->ToString();
}
```


## CPP Files

- Lexicon: Storage of all entries
- BinaryDict: Binary dictionary for faster deserialization
- CmdLineOutput: Output command line usage
- Common: Common definitions
- Config: Configuration loader
- Conversation: Conversion interface
- Converter: Controller of segmentation and conversion
- DartsDict: Darts dictionary
- Dict: Abstract class of dictionary
- DictConverter: Converts a dictionary from a format to another.
- DictEntry: Key-values pair entry
- DictGroup: Group of dictionaries
- Exception: Exceptions
- MarisaDict: Marisa dictionary.
- MaxMatchSegmentation: Implementation of maximal match segmentation
- Segmentation: Abstract segmentation
- Segments: Segmented text
- SerializableDict: Serializable dictionary interface
- SerializedValues: Binary format for dictionary values serialization.
- SimpleConverter: A high level converter
- TextDict: Text dictionary
- UTF8Util: UTF8 std::string utilities


## Dictionary

- TextDict (text)
- DartsDict (ocd)
- MarisaDict (ocd2)

