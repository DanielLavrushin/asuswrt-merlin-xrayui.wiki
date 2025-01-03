This guide explains the structure and functionality of the provided Xray client configuration. It is intended for users setting up an Xray client to route traffic through a VLESS proxy with `Reality security`.

## DNS Settings
Keep the DNS settings as provided:

![image](https://github.com/user-attachments/assets/031929b7-b71a-40f4-b563-fecb2594185c)

add 3 `simple` server items (click manage button inside the  `servers` row)
- `https+local://dns.google/dns-query`
- `1.1.1.1`
- `8.8.8.8`

![image](https://github.com/user-attachments/assets/4a8e6e57-202c-42dd-8bef-91666f871c61)

## Inbounds
Add a `DOKODEMO-DOOR` inbound
- **Port**: Use a port number, e.g., `58549`.
- **Tag**: Assign a tag (or keep the default one).
- **Network**: Select `tcp,udp`.
- **Follow Redirect**: Ensure this option is checked.

![image](https://github.com/user-attachments/assets/97ac3053-bcaa-453b-bd49-64088ac6ab9b)

## Outbounds

### Main outbound proxy
This step is critical for routing traffic correctly. Configure the outbound traffic depending on the Xray server's inbound listener. In this case, we use the robust vless+REALITY configuration.

#### VLESS
 - Add a `VLESS` outbound as a first proxy

![image](https://github.com/user-attachments/assets/43828821-8de6-42d6-bb6d-eaf74c80a5c2)

- Configuration Details:
   - Server Address: Specify the Xray server's IP address.
   - Server Port: Set the port used by the Xray server.
- Add a Client:
   - Provide the client ID (UUID) that matches the configuration on the remote Xray server.
   - Ensure the id in the client configuration is identical to the id set on the remote Xray server.

![image](https://github.com/user-attachments/assets/e2ea3fef-0596-49d4-a567-58a79caa2784)

- **Network** - select `tcp`
- **Security** - select `REALITY`

![image](https://github.com/user-attachments/assets/2ee712d9-605e-4d89-9aac-ceef7d9e6a2c)

REALITY Settings:
- **Server Name**: Specify the server name, e.g., dl.google.com.
- **Short ID**: Must match the server-side configuration.
- **Public Key**: Provided by the server.
- **Fingerprint**: Defines the fingerprint of the TLS Client Hello message. 
   - Use `chrome` or another valid fingerprint based on your setup.

### Second proxy
#### FREEDOM protocol
Add a second outbound with the `FREEDOM` protocol. Ensure this is second in the outbound order.

![image](https://github.com/user-attachments/assets/c19a7248-a0c0-466c-95ff-38ea8a1a1e21)

### Third proxy
#### BLACKHOLE protocol
Add a third outbound with the `BLACKHOLE` protocol. Use this to block unwanted traffic.

![image](https://github.com/user-attachments/assets/d128a8d1-a5bb-4f57-8afa-19071e80734f)
