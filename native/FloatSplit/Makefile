ARCHS = arm64 arm64e
TARGET := iphone:clang:latest:16.0
THEOS_PACKAGE_SCHEME = rootless

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = FloatSplit

FloatSplit_FILES = Tweak.m
FloatSplit_CFLAGS = -fobjc-arc -Wno-deprecated-declarations -Wno-unknown-pragmas
FloatSplit_FRAMEWORKS = Foundation UIKit QuartzCore CoreGraphics
FloatSplit_LIBRARIES = substrate

include $(THEOS_MAKE_PATH)/tweak.mk
