EDIFACT structure classes:

* class Interchange
** Boolean hasFunctionalGroups
** List<FunctionalGroup> groups
** List<Message> messages
* class Message:
** List<DataSegment> segments
* class DataSegment
** String code
** String value
** List<SegmentElement> elements
* abstract class SegmentElement
* class SimpleSegmentElement : SegmentElement
** String value
* class CompositeSegmentElement : SegmentElement
** List<String> values

Structure serialization / deserialization
* EdifactSerializer
* EdifactDeserializer

Message structure definition