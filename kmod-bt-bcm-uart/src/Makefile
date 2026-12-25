obj-m += btbcm.o
obj-m += hci_uart.o

hci_uart-y := hci_ldisc.o hci_h4.o hci_bcm.o hci_serdev.o

ccflags-y += -DCONFIG_BT_BCM \
             -DCONFIG_BT_HCIUART \
             -DCONFIG_BT_HCIUART_H4 \
             -DCONFIG_BT_HCIUART_BCM \
             -DCONFIG_BT_HCIUART_SERDEV \
             -UCONFIG_BT_HCIUART_BCSP \
             -UCONFIG_BT_HCIUART_ATH3K \
             -I$(src)
