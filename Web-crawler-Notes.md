  TO study:
  - consistent hashing. 
  - checkpointing using consistent hashing.
  - Robots Exclusion files. robot.txt
  - bytes - MB - TB - PB - Zillion Bytes.
  - DFS BFS of crawling of pages.
  - Path-ascending crawling.
  - Document Inpus Stream(DIS) for caching.
  - Queues - FIFO queue - to store URLs and remove the processed ones.
  - crawler traps.

Establish the feature scope and constraints
  1. it can crawl the entire Web and can be used to fetch hundreds of millions of Web documents.
  2. Modular : There could be newer document types that need to be downloaded and processed in the future.
  
Design considerations:
  1. Parsing Module : break down the parsing module into different sets of modules: one for HTML, another for images, or another for videos, where each module extracts what is considered interesting for that media type.
      a. Assume only HTML but it should be extensible.
      
   2. Protocols: HTTP. Extend to FTP etc.
   
   3. Size: 1 Billion web pages to crawl. Upper bound : 15B pages can be reached by crawler.
   
   4. RobotsExclusion.  The Robots Exclusion Protocol requires a Web crawler to fetch a special document called robot.txt which contains these declarations(which allows Webmasters to declare parts of their sites off-limits to crawlers.) from a Web site before downloading any real content from it.
   
Capacity Estimation:
  1. 15Billion pages: - 4 weeks.  15B / (4 weeks * 7 days * 86400 sec) ~= 6200 pages/sec
  2. Restricting to HTML pages: assume each page = 100KB + 500bytes of metadata per page. 15B * (100KB + 500) ~= 1.5 petabytes
      Assuming 70% capacity. which is using only 70% of space at any time. so total required space for 1.5 PB (1.5/0.7)= 2.14 petabytes.
      
      
 High Level Design:
  Basic steps:
  1. pick URL from unvisited list.
  2. Determine IP address of its host-name(DNS)
  3. Establish a connection to the host, download the document.
  4. Parse the document contents to look for new URLs.
  5. Add URLs to unvisited list.
  6. Process the downloaded document to store it, index its contents, etc.
  7. go to step 1.
  
  How to crawl: 
  BDS/DFS? - BFS us usually used. DFS can be used to save some handshaking overhead by just DFS all the URLs with the website.
  path-ascending crawling - In a given url, all the possible paths are crawled. For example, when given a seed URL of http://foo.com/a/b/page.html, it will attempt to crawl /a/b/, /a/, and /.
  
 Limitations:
 Large volume of Web pages: Prioritize downloads.
 Rate of change on web pages: Dynamic web pages, so a page might change by the time it is downloaded. Its a limitation. No solution.
 
 Main components:
  1. URL frontier: Store Unvisited URLs and prioritise URLs to crawl first.
  2. HTML Fetcher: To retrieve web page from server.(Also help in establish connection)
  3. Extractor: To extract links from HTML documents. 
  4. Duplicate Elimininator: Make sure content is not extracted twice.(Also process documents)
  5. Data store: Store the pages, URLs and other metadata.
  
 Detailed Design:
 https://www.lucidchart.com/invitations/accept/233f611c-d42d-41f6-b21d-43f34634a1df
 
 URL Frontlier - Multiple servers to process crawling multiple pages parallelly. Let’s also assume that our hash function maps each URL to a server which will be responsible for crawling it.
 
 Fault tolerance:
  - Use checkpointing. A crawl of the entire Web takes weeks to complete. To guard against failures, our crawler can write regular snapshots of its state to the disk. An interrupted or aborted crawl can easily be restarted from the latest checkpoint.
 
  - use consistent hashing to distributing load to other servers.
 
 
 Data Partitioning:
 
 We crawl based on HostName.
 We can use consistent hashing technique to devide URLs based on hostname.
 So Process and store data from each hostname using a different server. Each server will timely push snapshots to a remote server/s3 bucket to do check pointing.
 This storing of snapshots will ensure, if a server dies, another server can replace by taking the sanpshot.
 
 crawler traps:
 Can be used both ways.
 1. Sites can use traps to catch search engien crawler and boost their search ratings.
 2. Can be designed to catch crawlers used by spammers who are looking for sensitive data(like email id)