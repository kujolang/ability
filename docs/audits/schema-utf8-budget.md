# Ability schema byte budget

Validate serialized schemas against the documented 64 KiB limit in UTF-8 bytes. Multi-byte annotations contribute their complete byte length. The error code and schema contract remain the same.

The new regression uses an annotation that fits the character count and exceeds the byte limit. Contract tests, release verification, and the local application-assurance gate passed on Kujo 1.10.0.
