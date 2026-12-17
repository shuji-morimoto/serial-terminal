# Serial Terminal User Guide

Serial Terminal runs in a web browser. It requires no terminal software installation.

## Opening and connecting

1. Open serial-terminal.html directly in Microsoft Edge or Google Chrome on Windows. JavaScript and styles are embedded in the HTML, so this single file is all you need.
2. Use **Speed** at the top left to select the same baud rate as the device. The default is 9600 bps.
3. Click **Connect** next to **Speed**, then select and confirm the desired port (such as COM8) in the browser dialog. The terminal immediately connects at the selected baud rate and starts receiving data automatically.
4. Once connected, the same button changes to **Disconnect**, the status shows **Connected**, and keyboard focus automatically moves to the black terminal area.
5. Click **Disconnect** when finished. To change the port or baud rate, disconnect first, adjust the settings, then click **Connect** and select a port again.

Check the status on the right for progress.

## Sending and receiving

- Sent and received data appear in the black terminal area.
- Pressing Enter sends the line ending selected under **Send line ending**.
- In received data, the sequence selected under **Receive line ending** creates a line break. The terminal ignores unmatched CR and LF characters. If CRLF is selected, consecutive CR and LF characters produce one line break even if they arrive in separate chunks.
- Receive chunk boundaries do not create line breaks. Long lines wrap at the current terminal width. Wrapping affects only the display and leaves the sent and received data intact.
- CR, CRLF, and LF in pasted text are all converted to the selected send line ending before transmission.
- Each paste can send up to 1 MiB of UTF-8 data. If the data exceeds that limit, the terminal displays a message and skips the transmission.
- The character encoding is UTF-8.
- The terminal sends IME input, such as Japanese text, when you commit the composition. It retains data received during composition and displays it after you commit the text.
- Backspace sends 08, Delete sends 7F, and Tab sends 09.
- A received Backspace (08) removes one character from the end of the current line.
- Press Ctrl+C to copy selected text and Ctrl+V to paste.
- The terminal does not support ANSI escape sequences for cursor movement or text styling.

## Settings and display

- From left to right, the top bar contains **Speed**, **Connect/Disconnect**, **Local echo**, **Clear screen**, **Send line ending**, **Receive line ending**, the fixed communication settings, and the status.
- **Speed** offers 300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 38400, 57600, 115200, 230400, 460800, and 921600 bps. You can change it only while disconnected and when no connection or disconnection is in progress.
- **Send line ending** and **Receive line ending** let you set the send and receive line endings independently. The options are CR (0D), CRLF (0D 0A), and LF (0A). Both default to CR and can be changed while connected.
- Communication settings are fixed at 8 data bits, no parity, 1 stop bit, and no flow control.
- **Local echo** is off by default. Check the box only when needed.
  - When on, the terminal also displays successfully sent characters and inserts line breaks according to **Send line ending**. If the device echoes the same characters, they appear twice.
  - When off, the terminal sends typed characters and displays them only if the device echoes them.
- **Clear screen** clears the display and its retained history while keeping the connection open.
- The title is **Serial Terminal**. Select the port to use in the dialog that opens when you click **Connect**.
- The display retains approximately the most recent 65,000 characters. The block cursor stays solid while you type and starts blinking 0.5 seconds after the last input.
- Received data and local echo appear on the next animation frame. Consecutive chunks received within the same frame are combined into one display update. Display latency also depends on browser rendering and the connected device.

## Testing with a TX/RX loopback

With TX connected to RX, leave **Local echo** off, connect, and type in the terminal area. If the characters you send appear as received data, both sending and receiving are working. Turning **Local echo** on displays both the sent and received characters.

## Communication errors

- If you cannot open the port, close other terminal applications, check the device connection, and check Windows Device Manager.
- The terminal automatically recovers from recoverable receive buffer overruns without displaying a warning. Some data may be lost. Diagnostic information is logged to the browser's developer console.
- The terminal sets the communication buffer to 8 MiB and batches display updates by animation frame. If overruns recur, check whether the device can send less data.
- If you unplug the device, reconnect it, click **Connect**, and select the port again in the dialog.

Click **Close** to the right of the error message to hide the message area. It reappears if another error occurs.
