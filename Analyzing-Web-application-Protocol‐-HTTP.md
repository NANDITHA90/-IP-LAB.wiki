# A) HTTP GET & Response Messages (FILE - 1)

### **1)** Starting up Web Browser. 

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/633f3a78-a1d0-469a-96bd-b48a66501fdf)

### **2)** Starting the Wireshark Packet Sniffer.

**(Not beginning up the Packet Capture, just entered 'HTTP' at the Display-Filter-Specification Window)**

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/ba9fcf93-cd30-4ea9-8b7a-57c2cd2595f0)


### **3)** Waiting more than a minute (to ensure capturing all relevant packets), and then starting Wireshark packet capture.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/f5974489-1f33-4ed4-88c2-5b8021854ee6)

### **4)** Opening the following browser for the experiment.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/79756064-cc56-40c5-bc9b-b2b49205f5f9)

### **5)** Stopping Wireshark Packet Capture.


## Information from the above HTTP GET & Response Messages (File-1):

**1)** HTTP
- HTTP Version Running : **1.1**
- Version of HTTP (Server) : **1.1**

**2)** LANGUAGES(If any, accepted by the browser)
- **Accept-Language: en-US,en;q=0.9\r\n** (English - US)
Generic English, It does not specify any particular region.
- **( * )** The browser can accept any language for the response, like it has no specific language preferences and is open to receiving content in any language.

**3)** IP ADDRESS

- Computer's IP Address : **10.11.139.241**
- gaia.cs.umass.edu IP Address : **128.119.245.12**

**4)** STATUS CODE 

-  HTTP/1.1 200 OK (text/html)
- Status Code: **200**
- Status Code Description : **OK**

**5)** HTML FILE LAST MODIFIED

- **Friday, 04 Aug 2023 05:59:02 GMT\r\n**

**6)** CONTENT BYTES RETURNED

- Content length : **128**

**7)** INSPECTING THE RAW DATA IN THE PACKET CONTENT WINDOW

- **No**, all of the Headers can be found in the Raw Data.


# B) HTTP GET & Response Messages (FILE - 2)

### **1)** Starting up Web Browser (Cleared the Cache). 
- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/633f3a78-a1d0-469a-96bd-b48a66501fdf)

### **2)** Starting the Wireshark Packet Sniffer.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/71ebb4ee-e98e-441c-af5a-5481caa27ec2)

### **3)** Opening the following browser for the experiment.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/a497d718-cc62-44e1-ae68-54b00bf54529)

- After starting the Browser, Refreshing the Page again.

### **4)** Stopping the Wireshark packet capture and entering “http” in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/dcc72b98-ae9d-4f4a-abcd-d3eedfbd4229)


## Information from the above HTTP GET & Response Messages (File-2):

**8)** IF-MODIFIED-SINCE

- Available at the HTTP GET : **NO**

**9)**  SERVER EXPLICITLYRETURN THE CONTENTS OF THE FILE

- **YES**
- **Content-Type: text/html; charset=iso-8859-1\r\n**
- It typically means that the server explicitly returned the contents of an HTML file.
- The "text/html" type indicates that the response body contains HTML content that can be delivered and displayed.

**10)** SECOND HTTP GET REQUEST (from My browser to the Server)
- Available : **YES** 
- **If-Modified-Since: Sat, 05 Aug 2023 05:11:01 GMT\r\n**

**11)** STATUS CODE & PHRASE RETURNED
- Status Code: **304**
- **HTTP/1.1** Response Phrase: **Not Modified**
- Explicitly Returned ? **No**, the server did not explicitly return the file's contents in this case. 
- When the server returns a status code of 304 (Not Modified) in response to an HTTP request, it means that the requested resource has not been modified since the client's last request, and the server is not sending the actual contents of the file in the response.
- It indicates to the client that the requested resource has not changed since the client's last request, and the client can use its locally cached copy of the resource without downloading it again.
- (The server informs the client that it can use its locally cached version of the resource since the server's copy is still valid and unchanged.) 


# C) HTTP GET & Response Messages (FILE - 3)

### **1)** Starting up Web Browser (Cleared the Cache).

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/633f3a78-a1d0-469a-96bd-b48a66501fdf)

### **2)** Starting the Wireshark Packet Sniffer.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/c926d513-83ae-4938-be97-1a097c44ce88)

### **3)** Opening the following browser for the experiment.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/302b9399-a72d-4dee-a36b-717e6b0a40dd)
- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/3e94c0ce-21dd-4b76-8e5e-5018baa5acb5)

### **4)** Stopping the Wireshark packet capture and entering 'HTTP' in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/deda97c2-c32d-4012-a144-0fa27c58b655)

## Information from the above HTTP GET & Response Messages (File-3):

**12)** HTTP GET REQUESTS THE BROWSER SENT

- Sent Requests : **3**
- Packet Number (containing the GET message for the Bill or Rights) : **103**
- Packet No. : **103**

**13)** STATUS CODE & PHRASE (REQUEST)

- Packet Number : **175**
- Status Code: **200**
- Status Code Description: OK
- Response Phrase: **OK**

**14)** STATUS CODE & PHRASE (RESPONSE)

- Status Code: **404**
- Status Code Description: NOT FOUND
- Response Phrase : **NOT FOUND**

**15)** DATA CONTAINING TCP SEGMENTS (to carry the single HTTP response and the text of the Bill of Rights)

- TCP SEGMENTS : **5**

# D) HTTP GET & Response Messages (FILE - 4)

### **1)** Starting up Web Browser (Cleared the Cache).

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/633f3a78-a1d0-469a-96bd-b48a66501fdf)

### **2)** Starting the Wireshark Packet Sniffer.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/f49a4ac4-4eaa-4222-9885-dfecf2a637ce)


### **3)** Opening the following browser for the experiment.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/a074bac7-6471-45ca-9b34-7c425f922459)

### **4)** Stopping the Wireshark packet capture and entering 'HTTP' in the display-filter-specification window, so that only captured HTTP messages will be displayed later in the packet-listing window.

- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/4ab6f810-d15f-4690-9732-1d4ba5bbc087)

## Information from the above HTTP GET & Response Messages (File-4):

**16)** STATUS CODE & PHRASE (Server's Response at initial HTTP GET)

- Status Code: **401**
- Status Code Description: Unauthorized
- Response Phrase: **Unauthorized**

**17)** NEW FEILD (included in the HTTP GET message)
- **Authorization: Basic Og==\r\n**
- **Credentials: :**
- ![image](https://github.com/NANDITHA90/-IP-LAB/assets/85455463/8858df9f-a8e1-4823-8f5c-da24cd203d97)
