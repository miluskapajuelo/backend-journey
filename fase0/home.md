## Concepts
- URL: uniform resource locator 
 https: // www.example.com/blog?page=2&sort=new#comments
- domain: www.example.com
- path: /blog
- scheme or protocol: https
- query: page=2&sort=new#comments
- parameters: page, sort
- fragment: #comment: scroll to the segment(browser)

- Do we have the IP adress for example.com?
1. Browser's memory
2. Computer's memory
3. Ask DNS

- TCP: Transmission Control Protocol
ensures the conversation arrives, nothing lost, right order
1. syncronnize sync
2. syncronize acknoledge
3. acknoledge

- TLS: Transport Layer Security. (in the pass SSL but now TLS)
ensures the conversation is private, real websites
HTTP + TLS = HTTPS
1. website shows Browser, its ID (certificate)
2. Browser checks ( expired, right website)
3. share keys

- DNS: short for Domain Name Server
Catalog all domain name URLs and points them to the IP addressses of servers

### Steps in simple
1. Find the address: DNS, "Server not found"
2. Knock the door: TCP, "This site too long to respond"
3. Make it private: TLS, "Your connection is not private"
4. Ask for the page: HTTP, 404, 500 other codes

