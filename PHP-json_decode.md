mixed json_decode ( string $json [, bool $assoc = false [, int $depth = 512 [, int $options = 0 ]]] )

Parameters ¶

json
The json string being decoded.

This function only works with UTF-8 encoded strings.

Note:
PHP implements a superset of JSON as specified in the original » RFC 7159.
assoc
When TRUE, returned objects will be converted into associative arrays.

depth
User specified recursion depth.

options
Bitmask of JSON decode options. Currently there are two supported options. The first is JSON_BIGINT_AS_STRING that allows casting big integers to string instead of floats which is the default. The second option is JSON_OBJECT_AS_ARRAY that has the same effect as setting assoc to TRUE.

Return Values ¶

Returns the value encoded in json in appropriate PHP type. Values true, false and null are returned as TRUE, FALSE and NULL respectively. NULL is returned if the json cannot be decoded or if the encoded data is deeper than the recursion limit.

