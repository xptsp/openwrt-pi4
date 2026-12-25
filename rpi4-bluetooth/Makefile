include $(TOPDIR)/rules.mk

PKG_NAME:=rpi4-bluetooth
PKG_VERSION:=1.0.0
PKG_RELEASE:=1

PKG_LICENSE:=GPL-2.0-only
PKG_MAINTAINER:=Custom Build

include $(INCLUDE_DIR)/package.mk

define Package/rpi4-bluetooth
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Bluetooth
  TITLE:=Raspberry Pi 4B Onboard Bluetooth Meta-Package
  DEPENDS:=@TARGET_bcm27xx_bcm2711 \
    +brcm-bt-firmware-4345c0 \
    +kmod-bluetooth \
    +kmod-bt-bcm-uart \
    +bluez-libs \
    +bluez-utils \
    +bluez-daemon \
    +dbus
endef

define Package/rpi4-bluetooth/description
  Meta-package for Raspberry Pi 4B (CYW43455 / BCM4345C0) onboard Bluetooth.
  Pulls in kernel modules, firmware, BlueZ utilities, creates the board-specific
  firmware symlink, and installs/enables the btattach procd init service.
endef

define Build/Compile
endef

define Package/rpi4-bluetooth/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/btattach.init $(1)/etc/init.d/btattach

	$(INSTALL_DIR) $(1)/lib/firmware/brcm
	$(LN) BCM4345C0.hcd $(1)/lib/firmware/brcm/BCM4345C0.raspberrypi,4-model-b.hcd
endef

define Package/rpi4-bluetooth/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	/etc/init.d/dbus enable
	/etc/init.d/dbus start
	/etc/init.d/bluetoothd enable
	/etc/init.d/bluetoothd start
	/etc/init.d/btattach enable
	/etc/init.d/btattach start
}
exit 0
endef

define Package/rpi4-bluetooth/prerm
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	/etc/init.d/btattach stop
	/etc/init.d/btattach disable
}
exit 0
endef

$(eval $(call BuildPackage,rpi4-bluetooth))
