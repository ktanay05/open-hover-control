# Raspberry Pi Setup

## UART

On the tested Raspberry Pi 5, the working UART for physical pins 8/10 was:

/dev/ttyAMA0

Although /dev/serial0 pointed to /dev/ttyAMA10, loopback testing showed that /dev/ttyAMA0 was the device connected to GPIO14/GPIO15.

##UART Loopback Test
Physical pin 8  → Physical pin 10
GPIO14/TXD0     → GPIO15/RXD0

Run: sudo stty -F /dev/ttyAMA0 115200 cs8 -cstopb -parenb raw -echo
rm -f /tmp/uart_rx.bin
timeout 3 dd if=/dev/ttyAMA0 of=/tmp/uart_rx.bin bs=1 count=3 status=none &
sleep 1
echo -n "ABC" > /dev/ttyAMA0
sleep 1
od -An -tx1 -v /tmp/uart_rx.bin

Expected: 41 42 43
