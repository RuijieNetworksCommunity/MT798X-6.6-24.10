# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

ifeq ($(KERNEL_PATCHVER),6.18)
  PATCH_DIR:=$(CURDIR)/patches-6.18
endif

PKG_NAME:=rtl8261d
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/RuijieNetworksCommunity/rtl8261-phy-driver.git
PKG_SOURCE_DATE:=2026-04-21
PKG_SOURCE_VERSION:=19fa6fa8347026f35b6cb41a5785b76e0e315b14
PKG_MIRROR_HASH:=4970c50d1c9036b8df8dd3591ae23f55acf74597280393c9258890bdd5cd28c9

PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=StarField Xu <air_jinkela@163.com>

PKG_BUILD_PARALLEL:=1

PKG_PREPARED_DEPENDS+=CONFIG_LINUX_6_18
include $(INCLUDE_DIR)/package.mk

define KernelPackage/phy-rtl8261d
  DEPENDS:=+kmod-libphy
  SUBMENU:=Network Devices
  TITLE:=Realtek RTL8261D 10 Gigabit PHY driver
  FILES:=$(PKG_BUILD_DIR)/src/rtl8261d.ko
  AUTOLOAD:=$(call AutoLoad,18,rtl8261d,1)
endef

define Build/Compile
	+$(KERNEL_MAKE) $(PKG_JOBS) \
		M="$(PKG_BUILD_DIR)/src" \
		CONFIG_REALTEK_PHY_RTL8261D=m \
		modules
endef

$(eval $(call KernelPackage,phy-rtl8261d))
