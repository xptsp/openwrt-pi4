include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=bt-bcm-uart
PKG_VERSION:=1
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

KERNEL_HOST:=https://kernel.org
KERNEL_PATH:=pub/scm/linux/kernel/git/stable/linux.git/plain/drivers/bluetooth
KERNEL_BASE_URL:=$(KERNEL_HOST)/$(KERNEL_PATH)

BT_FILES:=btbcm.c btbcm.h btintel.h btqca.h hci_uart.h hci_ldisc.c hci_h4.c hci_bcm.c hci_serdev.c

define KernelPackage/bt-bcm-uart
  SUBMENU:=Other modules
  TITLE:=Broadcom HCI UART Bluetooth driver (hci_uart + btbcm)
  DEPENDS:=@TARGET_bcm27xx +kmod-bluetooth
  FILES:= \
    $(PKG_BUILD_DIR)/btbcm.ko \
    $(PKG_BUILD_DIR)/hci_uart.ko
  AUTOLOAD:=$(call AutoLoad,65,btbcm hci_uart)
endef

define KernelPackage/bt-bcm-uart/description
  Out-of-tree build of btbcm and hci_uart kernel modules with Broadcom
  and serdev support for Raspberry Pi 4 onboard Bluetooth (CYW43455).
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/Makefile $(PKG_BUILD_DIR)/
	$(foreach f,$(BT_FILES), \
		curl -fsSL "$(KERNEL_BASE_URL)/$(f)?h=v$(LINUX_VERSION)" -o "$(PKG_BUILD_DIR)/$(f)" || \
		curl -fsSL "$(KERNEL_BASE_URL)/$(f)?h=linux-6.12.y" -o "$(PKG_BUILD_DIR)/$(f)" || exit 1; \
	)
	sed -i 's/CONFIG_BT_HCIUART_BCSP/CONFIG_BT_HCIUART_BCSP_DISABLED/g; s/CONFIG_BT_HCIUART_ATH3K/CONFIG_BT_HCIUART_ATH3K_DISABLED/g' \
		$(PKG_BUILD_DIR)/hci_ldisc.c
endef

define Build/Compile
	$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)" modules
endef

$(eval $(call KernelPackage,bt-bcm-uart))
