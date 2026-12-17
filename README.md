# Web-Based Serial Communication Terminal

Serial Terminal runs in a web browser. It requires no terminal software installation.

## Opening and connecting

1. Open [serial-terminal.html](https://shuji-morimoto.github.io/serial-terminal/serial-terminal.html) directly in Microsoft Edge or Google Chrome on Windows. JavaScript and styles are embedded in the HTML, so this single file is all you need.
2. Use **Speed** at the top left to select the same baud rate as the device. The default is 9600 bps.
3. Click **Connect** next to **Speed**, then select and confirm the desired port (such as COM8) in the browser dialog. The terminal immediately connects at the selected baud rate and starts receiving data automatically.
4. Once connected, the same button changes to **Disconnect**, the status shows **Connected**, and keyboard focus automatically moves to the black terminal area.
5. Click **Disconnect** when finished. To change the port or baud rate, disconnect first, adjust the settings, then click **Connect** and select a port again.

Check the status on the right for progress.


## Guide
- [Guide in english](https://shuji-morimoto.github.io/serial-terminal/serial-terminal-guide.html)
- [Guide in japanese](https://shuji-morimoto.github.io/serial-terminal/serial-terminal-guide_jp.html)
