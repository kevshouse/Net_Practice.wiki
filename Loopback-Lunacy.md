## Oops
**We invented IPv6 in part to overcome the shortage of IPv4 addresses, but did you know that the inventers of the internet protocol lost 16 million precious addresses down the back of the sofa? **

***

## The loopback address 127.0.0.1
(and the entire 127.0.0.0/8 range) is considered "wasteful" in IPv4 addressing for the following reasons:

### 1. Massive Address Block
>  Reserved for a Single Use IPv4 Range Reserved: 127.0.0.0/8 (16,777,214 addresses: 127.0.0.1 to 127.255.255.254).

Actual Use: Only 127.0.0.1 is universally used for loopback. Other addresses in the range (e.g., 127.1.2.3) are rarely utilised.

***

## Criticism:
Allocating 16 million addresses for a feature that requires just one is seen as inefficient, especially given IPv4 address exhaustion.

### 2. Historical Design Flaw
> Original RFC 990 (1986): Reserved the entire /8 block for loopback, assuming future use cases for other addresses in the range.

**Reality:** No widespread need emerged for additional loopback addresses. Most systems and software hardcode 127.0.0.1.

> Modern Standards: RFC 6890 (2023) still designates 127.0.0.0/8 for loopback, perpetuating the inefficiency.

### 3. Limited Practical Use for Extra Addresses
Niche Applications:

>Some containers/virtual machines use addresses like 127.0.0.2 or 127.0.0.3 for isolated services.

>Testing tools (e.g., curl 127.23.45.67) can mimic remote connections locally.

Adoption: These use cases are rare, and most developers/adminstrators rely solely on 127.0.0.1.

### 4. Contrast with IPv6
**IPv6 Efficiency:** Loopback is a single address (::1), avoiding waste.

**IPv4 Shortcomings:** Highlights the lack of foresight in IPv4’s early design.

### 5. Opportunity Cost
Scarcity of IPv4: With only 4.3 billion IPv4 addresses (many already exhausted), dedicating 16 million to an underutilized feature is seen as a poor trade-off.

Alternative Solutions: A smaller block (e.g., /24 or /16) could have sufficed, freeing up millions of addresses.

### Why It Persists
**Backward Compatibility:** Changing the standard would break legacy systems and software.

**Network Stack Hardcoding:** Operating systems and networking libraries assume 127.0.0.1 as loopback.

### Key Takeaway
While 127.0.0.1 is critical for networking (testing, local services, and troubleshooting), reserving an entire /8 block for it reflects IPv4’s historical design limitations. In an era of IPv4 scarcity, this allocation is criticised as wasteful, but changing it is impractical due to entrenched standards.

Fun Fact: If 127.0.0.0/8 were reclaimed, it could provide enough addresses to replace all /24 subnets (~65,536 subnets)! 🌐

