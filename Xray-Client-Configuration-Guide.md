This guide explains the structure and functionality of the provided Xray client configuration. It is intended for users setting up an Xray client to route traffic through a VLESS proxy with `Reality security`.

## DNS Settings
Keep the DNS settings as provided:

![image](https://github.com/user-attachments/assets/c246e4bc-0878-44c1-a995-64d6f9f355e9)

- Ensure the tag field has some value, e.g. `dnsQuery`
- add 1 `simple` server item (click manage button inside the  `servers` row)
  - `https+local://dns.google/dns-query`

![image](https://github.com/user-attachments/assets/a829792a-9220-4e00-93f2-b32ba64eaf47)

## Inbounds
Add a `DOKODEMO-DOOR` inbound
- **Tag**: Assign a tag e.g. `all-in` (or keep the default one).
- **Port**: Use any available port number on your router, e.g., `5599`.
- **Network**: Select `tcp,udp`.
- **Follow Redirect**: Ensure this option is checked.

![image](https://github.com/user-attachments/assets/00a9241e-47d3-4799-886d-e0c078309230)

### Sniffing
Enable sniffing for the DOKODEMO inbound (press `sniffing` button next to it):

![image](https://github.com/user-attachments/assets/a7115a98-7922-44fe-b186-ec3e3cf9152b)

## Outbounds

### Main outbound proxy
This step is critical for routing traffic correctly. Configure the outbound traffic depending on the Xray server's inbound listener. In this case, we use the robust vless+REALITY configuration.

#### FREEDOM Outbound
Add the first outbound - `FREEDOM` protocol.

![image](https://github.com/user-attachments/assets/aeb53032-6ece-4042-8615-343a3cf47b23)

#### VLESS Outbound
Add a `VLESS` outbound as a first proxy

![image](https://github.com/user-attachments/assets/bfb8b3a2-6bf7-4835-97de-6befe1ee55d8)

- Configuration Details:
   - Server Address: Specify the Xray server's IP address.
   - Server Port: Set the port used by the Xray server.
- Add a Client:
   - Provide the client ID (UUID) that matches the configuration on the remote Xray server.
   - Ensure the id in the client configuration is identical to the id set on the remote Xray server.

#### Transport settings
Next, press the `transport` button to configure transport and security for the outbound.

![image](https://github.com/user-attachments/assets/aead9854-85bc-4a61-856f-ae078c1831ef)

- **Network** - select `tcp`
- **Security** - select `REALITY`

Then select `REALITY` from the dropdown and press `settings` button.

#### REALITY Settings:
- **Server Name**: Specify the server name, e.g., dl.google.com.
- **Short ID**: Must match the server-side configuration.
- **Public Key**: Provided by the server.
- **Fingerprint**: Defines the fingerprint of the TLS Client Hello message. 

<quote>Important to set the exact server name that is specified in the `dest` property of the server side config.</quote>

![image](https://github.com/user-attachments/assets/f57f5461-750b-4328-85d0-e1ccef57e959)

### BLACKHOLE protocol
Add a third outbound with the `BLACKHOLE` protocol. Use this to block unwanted traffic.

![image](https://github.com/user-attachments/assets/b064c38e-03c8-4d4f-b5f0-88ce74f7faaa)


## Routing rules
We need to define some rules to split domestic and foreign traffic. Xray can use its internal mechanisms to determine the traffic from different regions and then send them to different outbound proxies.

Be aware of the rules ordering, it is crucual for a correct setup.

![image](https://github.com/user-attachments/assets/92b10a81-c6d4-4593-ab0d-1a689fb5870a)

### Common domain lists
The  list contains some common domain names & ips, which can be used as `geosite:token` to perform routing or DNS filtering for domain names/ips that match those in the file.

You can use XRAYUI to download and setup community list by pressing the `update metadata` button in the Routing section

![image](https://github.com/user-attachments/assets/96986236-6221-4e9f-acd7-73a26f87b8dc)

### Rules
The configuration of routing rules depends on your specific scenario and how you intend to manage network traffic through the router. Below are examples of common setups.

#### Scenario 1: Forward All Traffic to Proxy
For a simple setup, you can forward all traffic to an outbound proxy:

- Add a new rule.
- Select proxy (e.g., vless) as the outbound.
- Apply the rule to all inbounds.
- Save the rule.

![image](https://github.com/user-attachments/assets/e60bfcfd-b439-4a2b-bd85-ea4ad3a21f23)

#### Scenario 2: Proxy YouTube Traffic

In this scenario, YouTube traffic is routed through the proxy, while all other traffic is sent directly.

#### First: Create a YouTube-Specific Rule
Add a rule to route all YouTube traffic through the proxy.

![image](https://github.com/user-attachments/assets/e812241c-20ab-420a-88b6-b17614e6d669)

#### Second: Create a Rule for All Other Traffic

Although not required if your first outbound is set to `direct` (e.g., `FREEDOM`), adding this ensures clarity.

![image](https://github.com/user-attachments/assets/ff83feda-ac84-419a-857e-2f5fbbe8e840)

Apply the changes.