#
# Copyright (C) 2026 Alexey Golyshin <stas2z@gmail.com>
#
# This is free software, licensed under the GNU General Public License v2.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=d01-plc
PKG_RELEASE:=1
PKG_LICENSE:=Proprietary
PKGARCH:=all

include $(INCLUDE_DIR)/package.mk

define Package/d01-plc
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Qualcomm QCA7550 powerline support for Xiaomi MiWiFi Mesh D01
  DEPENDS:=+open-plc-utils-plchost +open-plc-utils-modpib
endef

define Package/d01-plc/description
 Userspace support for the flashless Qualcomm QCA7550 powerline chip of
 the Xiaomi MiWiFi Mesh D01. Installs the vendor firmware and PIB, brings
 the fixed-link switch port up and keeps plchost running so the chip is
 loaded again after a reset. The firmware is taken from the vendor image
 and is not redistributable under a free license.
endef

define Package/d01-plc/conffiles
/etc/config/d01-plc
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/d01-plc/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/d01-plc.init $(1)/etc/init.d/d01-plc
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/d01-plc.config $(1)/etc/config/d01-plc
	$(INSTALL_DIR) $(1)/lib/firmware/plc/7500
	$(INSTALL_DATA) ./files/firmware/mac-release-X.nvm $(1)/lib/firmware/plc/7500/
	$(INSTALL_DATA) ./files/firmware/QCA7550_D01.pib $(1)/lib/firmware/plc/7500/
endef

$(eval $(call BuildPackage,d01-plc))
