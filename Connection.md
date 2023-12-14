<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="RoboDogLooks.css">
</head>
<body>
    <h1>Connecting To The Dog</h1>
    <h2>How to Connect to The Dog Wired</h2>
    <ol>
        <li>Have the dog on the ground flat, turned on.</li>
        <li>Plug in an HDMI cable and a keyboard and mouse into the right side on the Robot Dog's back when standing over/behind it. It is best to use a USB hub to connect the keyboard and mouse.</li>
        <li>Open up a terminal and type "sudo ifconfig wlan0 up" and "sudo ifconfig wlan2 up" to turn on the dog's internet for computers to connect to the dog remotely.</li>
    </ol>
    <h2>Connecting Remotely using SSH</h2>
    <ol>
        <li>Type "ifconfig" in the terminal to see internet connections. You can find the dog's IP address there.</li>
        <li>Open "PuTTy" from the computer you want to use to access the dog.</li>
        <li>While in "PuTTy", type in the RoboDog's IP address in the "Host Name" box.</li>
        <li>When the connection is successful, login with the information in the blue book for robodog documentation located in the back of the class. 
            </li>
<ul>
        <li>If it doesn't connect, either the internet isn't working, or you got the wrong IP address. If either of those isn't the case, ask the teacher for help.
        <li>The IP address of the dogs usually starts with 172.16.3.xxx, so if it doesn't, look again, check your connection, and ask for help.
<ul>
    </ol>
    <h2>Send File To Dog</h2>
    <ol>
        <li>In the command prompt on your windows machine, type in "pscp filename pi@IPAddress/home/pi" from the directory you want the file copied.</li>
    </ol>
<ul>
        <li>EXAMPLE: Sending a file called "index.html" from the "Documents" folder to a raspberry pi with an IP address of 192.167.24.3.</li>
        - First, you would type cd Documents, assuming that you change the directory as soon as you open command prompt. (Otherwise, you would click on the top bar in file explorer to highlight the directory, ctrl+c to copy, and right click in the command prompt to paste.)
<br>
        - Then, after pressing enter on the keyboard, you would type "pscp index.html pi@192.167.24.3/home/pi"
<br>
        - You should be able to see your file in the raspberry pi by typing "ls" in the terminal
</ul>

</body>
</html>