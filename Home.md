## Synopsis
[**ipv6::isIpv6** _IpAddr_](#tag_isIpv6)

[**ipv6::normalize** _IpAddr_](#tag_normalize)

[**ipv6::suppress** _IpAddr_](#tag_suppress)

[**ipv6::contract** _IpAddr_](#tag_contract)

[**ipv6::mask** _IpAddr_](#tag_mask)

[**ipv6::equal** _IpAddr1 IpAddr2_](#tag_equal)

[**ipv6::prefix** _IpAddr_](#tag_prefix)

[**ipv6::nextIP** _IpAddr ?Offset?_](#tag_nextIP)

[**ipv6::nextNet** _IPPrefix ?Offset?_](#tag_nextNet)

[**ipv6::isOverlap** _IPPrefix1 IPPrefix2_](#tag_isOverlap)

[**ipv6::reduceToAggregates** _PrefixList_](#tag_reduceToAggregates)

[**ipv6::collapse** _PrefixList_](#tag_collapse)

[**ipv6::subtract** _PosPrefixList NegPrefixList_](#tag_subtract)

[**ipv6::expandSubnet** _IPPrefix NewMask ?**-offset** count? ?**-lastNet** IPPrefix? ?**-skip** count?_](#tag_expandSubnet)

[**ipv6::ipv6ToEthMulticast** _IpAddrList_](#tag_ipv6ToEthMulticast)
<br><br>

##  Description
This package provides a set of commands to help in parsing, comparing and manipulating IPv6 addresses in Tcl. It is based on tcllib_ip package.
<br><br>

## COMMANDS

<a name="tag_isIpv6"></a>**ipv6::isIpv6** _IpAddr_

Checks if given string is IPv6 address. Returns boolean value.

```
ipv6::isIpv6 ::1/127
% 1
ipv6::isIpv6 2002::1g
% 0
```
<br><br>

<a name="tag_normalize"></a>**ipv6::normalize** _IpAddr_

Convert an IPv6 address into a fully expanded form.

```
ipv6::normalize ::
% 0000:0000:0000:0000:0000:0000:0000:0000
ipv6::normalize 2001:1:2::a/128
% 2001:0001:0002:0000:0000:0000:0000:000A/128
```
<br><br>

<a name="tag_suppress"></a>**ipv6::suppress** _IpAddr_

Suppress leading zeros in ipv6 address.

```
ipv6::suppress 2001:0001:0002:0000:0000:0000:0000:000A/128
% 2001:1:2:0:0:0:0:A/128
```
<br><br>

<a name="tag_contract"></a>**ipv6::contract** _IpAddr_

Returns compact form of ipv6 address.

```
ipv6::contract 2002:0000:0000:0001:0000:0000:0000:0002
% 2002:0:0:1::2
```
<br><br>

<a name="tag_mask"></a>**ipv6::mask** _IpAddr_

Get prefix length from provided ipv6 address.

```
ipv6::mask 2002:0:0:1::2
% 128
ipv6::mask 2002:0:0:1::2/64
% 64
```
<br><br>

<a name="tag_equal"></a>**ipv6::equal** _IpAddr1 IpAddr2_

Compare ipv6 addresses with each other. Returns boolean value.

```
ipv6::equal 2001::1/64 2001::2/64
% 1
ipv6::equal 2001::1 2001::2
% 0
```
<br><br>

<a name="tag_prefix"></a>**ipv6::prefix** _IpAddr_

Returns network of provided ipv6 address.

```
ipv6::prefix 2002:1234:5678:1234:abcd:effe:dcba:abcd/64
% 2002:1234:5678:1234::
ipv6::prefix 2002:1234:5678:1234:abcd:effe:dcba:abcd/32
% 2002:1234::
```
<br><br>

<a name="tag_nextIP"></a>**ipv6::nextIP** _IpAddr ?Offset?_

Calculate new ipv6 address by adding offset.

```
ipv6::nextIP ::1
% ::2
ipv6::nextIP 2002:abcd::6 4
% 2002:ABCD::A
```
<br><br>

<a name="tag_nextNet"></a>**ipv6::nextNet** _IPPrefix ?Offset?_

Calcuale new IPv6 network by adding offset.

```
ipv6::nextNet 2001:1:2:3::a/64
% 2001:1:2:4::
ipv6::nextNet 2001:1:2:3::a/64 4
% 2001:1:2:7::
```
<br><br>

<a name="tag_isOverlap"></a>**ipv6::isOverlap** _IPPrefix1 IPPrefix2_

Check if seconds prefix is overlapping with the first one. Returns boolean value.

```
ipv6::isOverlap 2001:1234::/32 2001:1234:5678::/64
% 1
```
<br><br>

<a name="tag_reduceToAggregates"></a>**ipv6::reduceToAggregates** _PrefixList_

Given list of ipv6 prefixes, this command checks if prefixes overlap and returns list of ipv6 prefixes with least prefix length.

```
ipv6::reduceToAggregates {2002:2222::/32 2002::/16 5000::/4 4000::/2}
% 2002::/16 4000::/2
```
<br><br>

<a name="tag_collapse"></a>**ipv6::collapse** _PrefixList_

Given list of ipv6 prefixes, this command summarizes contiguous IPv6 prefixes to an aggregate network.

```
ipv6::collapse {2002:2002::/31 2002:2001::/32 2002:2000::/32 2002:2004::/32 2002:2005::/32}
% 2002:2000::/30 2002:2004::/31
```
<br><br>

<a name="tag_subtract"></a>**ipv6::subtract** _PosPrefixList NegPrefixList_

Given lists of ipv6 prefixes this command subtracts second list of prefixs from the first one and returns new list of ipv6 prefixes.

```
ipv6::subtract 2002:2000::/30 2002:2000::/32
% 2002:2002::/31 2002:2001::/32
ipv6::subtract 2002:2000::/30 {2002:2000::/32 2002:2001::/32}
% 2002:2002::/31
ipv6::subtract {2002:2000::/30 2003:2000::/30} {2002:2000::/32 2002:2001::/32 2003:2000::/31}
% 2003:2002::/31 2002:2002::/31
```
<br><br>

<a name="tag_expandSubnet"></a>**ipv6::expandSubnet** _IPPrefix NewMask ?**-offset** count? ?**-lastNet** IPPrefix? ?**-skip** count?_

Calculate subnets by providing IPv6 prefix and desired prefix length.
optional arguments:
  * -offset<br/>
      Number of subnets to be returned. Default 0, returns all subnets.
  * -lastNet<br/>
      Calculates new subnets after given ipv6 network. Default IPPrefix.
  * -skip<br/>
      Start calculating subnets after given offset. Default 0.

```
ipv6::expandSubnet 2001:2::/62 64
% 2001:2::/64 2001:2:0:1::/64 2001:2:0:2::/64 2001:2:0:3::/64
ipv6::expandSubnet 2001:2::/62 64 -lastNet 2001:2:0:1::/64
% 2001:2:0:2::/64 2001:2:0:3::/64
ipv6::expandSubnet 2001:2::/62 64 -skip 2
% 2001:2:0:2::/64 2001:2:0:3::/64
ipv6::expandSubnet 2001:2::/56 64 -offset 4
% 2001:2::/64 2001:2:0:1::/64 2001:2:0:2::/64 2001:2:0:3::/64
ipv6::expandSubnet 2001:2::/56 64 -offset 4 -lastNet 2001:2:0:3::/64
% 2001:2:0:4::/64 2001:2:0:5::/64 2001:2:0:6::/64 2001:2:0:7::/64
ipv6::expandSubnet 2001:2::/56 64 -offset 4 -lastNet 2001:2:0:3::/64 -skip 4
% 2001:2:0:8::/64 2001:2:0:9::/64 2001:2:0:A::/64 2001:2:0:B::/64

```
<br><br>

<a name="tag_ipv6ToEthMulticast"></a>**ipv6::ipv6ToEthMulticast** _IpAddrList_

Given list of ipv6 multicast addresses, returns mapping to ethernet multicast address.

```
ipv6::ipv6ToEthMulticast {ff01::1 ff05::abcd:1234}
% 333300000001 3333abcd1234
```
<br><br>


There are counterpart commands which start with uppercase letter (ipv6::Prefix ipv6::NextIP ipv6::NextNet ipv6::ReduceToAggregates ipv6::Collapse ipv6::Subtract ipv6::ExpandSubnet). Difference is in return value, which is in fully expanded format.



























