##  Description
This package provides a set of commands to help in parsing, comparing and manipulating IPv6 addresses in Tcl. It is based on tcllib_ip package.

## COMMANDS

**ipv6::isIpv6** IpAddr

Checks if given string is IPv6 address. Returns boolean value 1 for True 0 for False.

`ipv6::isIpv6 ::1/127`

`% 1`

`ipv6::isIpv6 2002::1g`

`% 0`

**ipv6::normalize** IpAddr

Convert an IPv6 address into a fully expanded format.

`ipv6::normalize ::`

`% 0000:0000:0000:0000:0000:0000:0000:0000`

`ipv6::normalize 2001:1:2::a/128`

`% 2001:0001:0002:0000:0000:0000:0000:000A/128`

**ipv6::suppress** IpAddr

Suppress leading zeros in ipv6 address.

`ipv6::suppress 2001:0001:0002:0000:0000:0000:0000:000A/128`

`% 2001:1:2:0:0:0:0:A/128`

**ipv6::compress** IpAddr

Suppress leading zeros and replace contiguous zero nibbles with double colon.

`ipv6::compress 2002:0000:0000:0001:0000:0000:0000:0002`

`% 2002:0:0:1::2`

**ipv6::mask** IpAddr

Get prefix length from provided ipv6 address.

`ipv6::mask 2002:0:0:1::2`

`% 128`

`ipv6::mask 2002:0:0:1::2/64`

`% 64`

**ipv6::equal** IpAddr1 IpAddr2

Compares to ipv6 addresses to each other. Returns boolean value.

`ipv6::equal 2001::1/64 2001::2/64`

`% 1`

`ipv6::equal 2001::1 2001::2`

`% 0`

**ipv6::prefix** IpAddr

Returns network of provided ipv6 address.

`ipv6::prefix 2002:1234:5678:1234:abcd:effe:dcba:abcd/64`

`% 2002:1234:5678:1234::`

`ipv6::prefix 2002:1234:5678:1234:abcd:effe:dcba:abcd/32`

`% 2002:1234::`

**ipv6::nextIP** IpAddr ?Offset?

Calculate new ipv6 address by adding offset to the provided ipv6 address.

`ipv6::nextIP ::1`

`% ::2`

`ipv6::nextIP 2002:abcd::6 4`

`% 2002:ABCD::A`

**ipv6::nextNet** IPPrefix ?Offset?

Calcuale new IPv6 network by adding offset to the provided ipv6 prefix.

`ipv6::nextNet 2001:1:2:3::a/64`

`% 2001:1:2:4::`

`ipv6::nextNet 2001:1:2:3::a/64 4`

`% 2001:1:2:7::`

**ipv6::isOverlap** IPPrefix1 IPPrefix2

Checks if seconds prefix is overlapping with the first one. Returns boolean value.

`ipv6::isOverlap 2001:1234::/32 2001:1234:5678::/64`

`% 1`

**ipv6::reduceToAggregates** PrefixList

Given list of ipv6 prefixes, this command checks if prefixes overlap and returns list of ipv6 prefixes with least prefix length.

`ipv6::reduceToAggregates {2002:2222::/32 2002::/16 5000::/4 4000::/2}`

`% 2002::/16 4000::/2`

**ipv6::collapse** PrefixList

Given list of ipv6 prefixes, this command summarizes contiguous IPv6 prefixes to an aggregate network.

`ipv6::collapse {2002:2002::/31 2002:2001::/32 2002:2000::/32 2002:2004::/32 2002:2005::/32}`

`% 2002:2000::/30 2002:2004::/31`

**ipv6::subtract** PosPrefixList NegPrefixList

Given lists of ipv6 prefixes this command subtracts second list of prefixs from the first one and returns new list of ipv6 prefixes.

`ipv6::subtract 2002:2000::/30 2002:2000::/32`

`% 2002:2002::/31 2002:2001::/32`

`ipv6::subtract 2002:2000::/30 {2002:2000::/32 2002:2001::/32}`

`% 2002:2002::/31`

`ipv6::subtract {2002:2000::/30 2003:2000::/30} {2002:2000::/32 2002:2001::/32 2003:2000::/31}`

`% 2003:2002::/31 2002:2002::/31`



























