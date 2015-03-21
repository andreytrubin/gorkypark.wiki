Use-case|REST|Requires auth|JSON request|JSON response
--------|----|-------------|------------|--------------
Register|Yes|No|See user table|None
Encrypt user password with salt|N/A|N/A|N/A|N/A|
Authenticate|Yes|No|login, encrypted (AES) pasword|securityToken
List attactions|Yes|No|nothing|name, id
Attaction details|Yes|No|id|name, description, base64-encoded image, price child, price adult
Purchase|Yes|Yes|securityToken, [{id, child quanity, child price, adult quanity, adult price}]|None
List purchases|Yes|Yes|securityToken|[{id, child quanity, child price, adult quanity, adult price}], date/time
Send email upon purchase|No|N/A||
Generate tickets upon purhase|No|N/A||