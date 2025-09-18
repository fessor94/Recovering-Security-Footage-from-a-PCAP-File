# **Analyzing the .PCAP with Wireshark**

### **Tools Used**

 - [ ] Wireshark – for packet analysis and TCP stream extraction
 - [ ] Linux Command Line – to run tools and manage files
 - [ ] Scalpel – for file carving (extracting .jpg files)
 - [ ] FFmpeg – to compile extracted images into a video

### Step 1: **Analyzing the .PCAP with Wireshark**

 - [ ] Open the .pcap file in Wireshark.
 - [ ] Identify packets transmitting .jpg images (look for JFIF or image headers).
 - [ ] Use "Follow TCP Stream" to review the whole conversation
 - [ ] Convert the whole conversation stream to raw data.
 - [ ] Save the raw TCP stream as a .txt file (this will contain the binary image data).
<img width="1592" height="861" alt="1" src="https://github.com/user-attachments/assets/8ef407c0-afe6-47c6-854a-bc2821926847" />
<img width="1600" height="862" alt="2" src="https://github.com/user-attachments/assets/8db0938b-6a46-4e3f-8f0b-1d10c87a6142" />

### Step 2: **Carving Image Files with Scalpel**

 - [ ] Install Scalpel:<br>
`sudo apt install scalpel`

 - [ ] Edit the config file:<br>
`sudo nano /etc/scalpel/scalpel.conf`

 - [ ] Uncomment the file types you want to extract (e.g., jpg, JFIF).

 - [ ] Run Scalpel to extract images:<br>
`scalpel raw.txt -o output_dir`

 - [ ] This will output recovered image files into output_dir.
<img width="1282" height="156" alt="3" src="https://github.com/user-attachments/assets/d60a9f24-12f6-48af-bf75-132cd90f151c" />
<img width="1587" height="846" alt="4" src="https://github.com/user-attachments/assets/474154b2-dc5b-4f8b-a441-221f6bcb608c" />
<img width="1582" height="761" alt="5" src="https://github.com/user-attachments/assets/9a28ff74-e692-45d0-8c3e-959502f91c1d" />

### Step 3: **Creating a Video with FFmpeg**

 - [ ] Ensure images are named sequentially (e.g., image001.jpg, image002.jpg, ...).

 - [ ] Run FFmpeg:<br>
`ffmpeg -framerate 30 -i image%03d.jpg -c:v libx264 -pix_fmt yuv420p output.mp4`

- [ ] This command creates a video (output.mp4) from the image sequence at 30fps.
### **Here is a complete video form the combined .jpg images**
https://github.com/user-attachments/assets/1a2f67f5-ccb0-480f-bc19-135dcc4b33a2

