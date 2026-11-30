# DNS (Domain Name System) and How Domain Resolution Works

## 1. What is DNS?

DNS stands for **Domain Name System**. It is a system that translates human-readable domain names into IP addresses that computers use to communicate over a network.

For example:

- Domain name: `www.google.com`
- IP address: An IP address associated with Google's server

Humans find domain names easier to remember than numerical IP addresses. DNS makes it possible to access websites using domain names instead of remembering their IP addresses.

**In simple words:** DNS works like the phonebook of the internet. It finds the IP address associated with a domain name.

## 2. Why is DNS Important?

DNS is important because:

1. It converts domain names into IP addresses.
2. It makes accessing websites easier.
3. It helps devices locate servers on the internet.
4. It supports services such as email delivery.
5. It helps applications communicate with remote servers.

Without DNS, users would generally need to remember IP addresses to access internet services.

## 3. How Domain Resolution Works

Domain resolution is the process of finding the IP address associated with a domain name.

When you enter `www.google.com` into your browser, the following steps take place:

### Step 1: User Enters a Domain Name

The user enters `www.google.com` in the browser.

The computer needs to find the IP address associated with this domain.

### Step 2: Browser and Operating System Cache

The browser and operating system may check their DNS caches for a previously resolved IP address.

If a valid cached result exists, it can be used without performing a new DNS lookup.

### Step 3: DNS Resolver

If the answer is not cached, the computer sends a DNS query to a recursive DNS resolver.

This resolver is commonly provided by an ISP or a public DNS service.

Examples:
- Google DNS: `8.8.8.8`
- Cloudflare DNS: `1.1.1.1`

### Step 4: Root DNS Server

If the resolver does not already know the answer, it queries a Root DNS server.

The Root DNS server directs the resolver to the appropriate Top-Level Domain (TLD) DNS server.

### Step 5: TLD DNS Server

The TLD server handles domain extensions such as:

- `.com`
- `.org`
- `.net`
- `.in`

For example, the `.com` TLD server directs the resolver toward the authoritative DNS server for `google.com`.

### Step 6: Authoritative DNS Server

The authoritative DNS server contains the DNS records for the domain.

It provides the requested record, such as the IP address associated with the domain.

### Step 7: IP Address Returned

The resolver returns the IP address to the user's computer and may cache the result according to its TTL.

The browser can now connect
