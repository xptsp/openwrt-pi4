include $(TOPDIR)/rules.mk

PKG_NAME:=brcm-bt-firmware-4345c0
PKG_VERSION:=1.2.13
PKG_RELEASE:=2

PKG_SOURCE:=BCM4345C0.hcd
PKG_SOURCE_URL:=https://github.com/RPi-Distro/bluez-firmware/raw/refs/heads/pios/trixie/debian/firmware/broadcom/
PKG_HASH:=skip

PKG_LICENSE:=Proprietary
PKG_MAINTAINER:=Custom Build

include $(INCLUDE_DIR)/package.mk

define Package/brcm-bt-firmware-4345c0
  SECTION:=firmware
  CATEGORY:=Firmware
  TITLE:=Broadcom BCM4345C0 Bluetooth Firmware for Raspberry Pi 4
  URL:=https://github.com/RPi-Distro/bluez-firmware
endef

define Package/brcm-bt-firmware-4345c0/description
  Broadcom BCM4345C0 Bluetooth HCI firmware patch (.hcd) for Raspberry Pi 4B.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) $(DL_DIR)/$(PKG_SOURCE) $(PKG_BUILD_DIR)/
endef

define Build/Compile
endef

define Package/brcm-bt-firmware-4345c0/install
	$(INSTALL_DIR) $(1)/lib/firmware/brcm
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/$(PKG_SOURCE) $(1)/lib/firmware/brcm/BCM4345C0.hcd
endef

$(eval $(call BuildPackage,brcm-bt-firmware-4345c0))
