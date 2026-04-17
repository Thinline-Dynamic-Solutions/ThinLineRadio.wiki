# How to Set Up a Cloudflare Tunnel For Windows 
#### [Made by Michael Chambers with Scribe](https://scribehow.com/shared/How_to_Set_Up_a_Cloudflare_Tunnel_For_Windows__63S2JtfJRiGAuR1qwmX1WQ)
Learn how to establish a secure Cloudflare Tunnel to connect your local network services to the internet safely. This guide provides a clear walkthrough for configuring your connector, installing the necessary software, and routing your web traffic.

#### Account Access


1\. Navigate to [dash.cloudflare.com](https://dash.cloudflare.com)

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/c330b8e0-4fd3-4e63-a9aa-b9102a994f23/sps-redacted-5831f594ce0040499657f5bff3f1a6b0_8c3331b95c90451389778a7d65d12b3e_text_export.jpeg)


2\. Click "Log in" on the Cloudflare homepage, if you don't have a Cloudflare account create one and grab yourself a domain.

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/056fe48b-d330-4490-8674-4c4b1939fb57/sps-redacted-699acf8bc0c04faa8d685c192fddaf0f_18586887c92e408985b7aa500b343599_text_export.jpeg)


3\. Complete the Turnstile verification challenge

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/4fcc1dcf-e0d4-49e5-b09e-79f3462a4844/sps-redacted-931abb899e8342e4a985c8f810e05f54_f5b0ec97957a4b7191ec948bdce63e04_text_export.jpeg)


4\. Click "Log in" to access your account dashboard

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/0bf02a21-d32d-404e-a3c2-5de49068b41e/sps-redacted-c00660eb91ea49ac97b3dbfd1dd7b8f3_abc9ef698bf641ceab86af0a07f80c74_text_export.jpeg)


#### Zero Trust Dashboard


5\. Select "Zero Trust" from the sidebar

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/9cc76188-6cde-42cf-a199-26ef70431dcc/sps-redacted-e0d4c18b736047faa3689f1b2763dbb2_033dc52432de46ea8e6fcba25b31ac88_text_export.jpeg)


6\. Navigate to Networks > Connectors

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/33cb3c81-1bfa-477c-855b-b4de1ac595a9/stack_animation.webp)


#### Tunnel Creation


7\. Click "Create a tunnel"

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/d173166c-0da4-4d59-b672-a2bc86e040db/sps-redacted-1a3693e2bee24c93a700fe441d520bc1_02dab25ead0a4cabad6cc325c6bf1622_text_export.jpeg)


8\. Select "Cloudflared" as the tunnel type

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/0bb574ef-d5ce-4ec8-bdf2-86716e550021/sps-redacted-aee2838210c845e3b94f4b925ae454a1_4df35687959a4615bb15a40fb0fd7b07_text_export.jpeg)


9\. Enter a name for your tunnel and click "Save tunnel"

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/8586babd-5a64-4eb1-bfa2-1235c1c910c5/stack_animation.webp)


#### Connector Installation


10\. Download the connector installer from [https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.msi](https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-windows-amd64.msi)

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/6464694c-c5f5-49e7-a443-9e506e6253a7/sps-redacted-d5039927a5384e1d9d2cf3d742848180_63537026ae7a4e349db62bfcf9f4d3f4_text_export.jpeg)


11\. Copy the installation command to your clipboard

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/3610e807-80f6-4970-b8f1-d2fc9bd18ea6/sps-redacted-921935283f904ad8a282415dc66b1832_c824ed7368b44ab0a7e7bbe31d3c19e8_text_export.jpeg)


12\. Search for Command Prompt and select "Run as administrator"

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/d9e30a1f-b0ab-422f-99be-fbd2f7acb5bc/stack_animation.webp)


13\. Paste the command into the terminal and press Enter to install the service

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/1e120a49-8997-40db-a6cf-f0385adbe785/stack_animation.webp)


#### Traffic Routing


14\. Click "Next" to move to routing configuration

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/0713bcfb-de1e-43b7-ae67-a64b028917af/sps-redacted-53a0770627924b75a1c11b5a01901ff7_32b9a52ef252436cad73fc7aace1cb84_text_export.jpeg)


15\. Enter your desired subdomain and select your domain from the dropdown

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/dba46fd4-1d82-42ae-8a0f-2d6e184a99d2/stack_animation.webp)


16\. Set the service type to HTTP and enter your local application URL

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/0d0d9b10-8cc2-4367-9f77-b9d197072d02/stack_animation.webp)


17\. Click "Complete setup" to finalize the tunnel

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/efef14ac-44fe-45ed-bb7c-ec22a6042dcd/sps-redacted-bcffec2731ea49ec85823dedd1398733_cf5d11d4b1704d42a886d1440a5ab57b_text_export.jpeg)


18\. Navigate to your new tunnel URL to verify the connection

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/3d4e1d6e-6279-49e0-8ff8-259ed84aae6a/sps-redacted-5ffc970e2691480ba79a96ce5521fac7_7633ec7b176a4f70859c87842837ab89_text_export.jpeg)


19\. Click "TLR-ThinLine Radio"

![](https://colony-recorder.s3.amazonaws.com/files/2026-04-17/ebb87829-2626-45c4-a2bd-cba8d66a78b6/sps-redacted-f0fc2647026748249ef7e9e04c1def25_de3c8cb3516d4b4ea85043e8818a4c4a_text_export.jpeg)
#### [Made with Scribe](https://scribehow.com/shared/How_to_Set_Up_a_Cloudflare_Tunnel_For_Windows__63S2JtfJRiGAuR1qwmX1WQ)


