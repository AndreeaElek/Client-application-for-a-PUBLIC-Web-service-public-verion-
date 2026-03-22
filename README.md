# Client-application-for-a-PUBLIC-Web-service-public-verion-

-Overview-

The Public Currency Web Client is a high-performance, real-time application built in C++ that enables dynamic currency exchange calculations. It utilizes the HTTPS protocol to ensure secure and reliable data retrieval from a professional financial web service, providing users with the most accurate market rates available.


-Key Conversion Capabilities-

The system supports universal, bi-directional conversion across 160+ global currencies by interfacing with the ExchangeRate-API gateway: This system offers:
*Dynamic Pairing: The user can define any source (Base) and any destination (Target) currency.
* Live Market Access: Rates are fetched in real-time via the cloud, replacing the need for a static local database.
* High Precision: Performs floating-point calculations to ensure accuracy in financial reporting


-System Architecture-

The application follows a Decentralized Client-Service model using modern web protocols:
* The Web API (Cloud Server): Acts as the global "data engine." It hosts a live database of exchange rates and serves requests via a secure RESTful gateway. By offloading logic to the cloud, the system ensures data freshness without local maintenance.
* The Client (Local Engine): Serves as the user interface and processing unit. It manages the SSL/TLS handshake for security, handles user inputs, and utilizes a dedicated JSON parsing engine to translate complex web data into human-readable results.


-Technical Specifications & Requirements-
 
To ensure optimal performance and security, the software is deployed with the following specifications:
* Language: C++
* Network Protocol: HTTPS (Hypertext Transfer Protocol Secure) for encrypted, "lossless" data exchange
* Operating System: Windows 10/11
* Dependencies: libcurl (for managing complex web transfers and SSL/TLS security), nlohmann/json (or high-speed, header-only data extraction), cacert.pem (standard CA bundle for secure peer verification)


-Deployment & Usage Instructions -

Step 1 -> Initialization: Ensure the libcurl.dll and cacert.pem files are in the same directory as the executable. No local server startup is required as the application connects directly to the global API.

Step 2 -> Access: Launch converter.exe. Upon connection, the user is greeted with an interactive session.

Step 3: Iterative Workflow

* Input Base: Enter the 3-letter source currency (e.g., EUR).
* Input Target: Enter the 3-letter target currency (e.g., RON).
* Input Value: Provide the amount to be converted.
* Review Output: The system displays the live rate and the total converted value.
* Repeat or Exit: The system prompts the user (Y/N) to continue the session or terminate the connection.


