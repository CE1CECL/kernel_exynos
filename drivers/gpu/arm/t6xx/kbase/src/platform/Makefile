KBASE_PATH = $(src)/../../..
KBASE_SRC_PATH = $(src)/../..
KBASE_PLATFORM_PATH = $(KBASE_SRC_PATH)/platform_dummy
OSK_PATH = $(src)/../../osk/src/linux/include
UMP_PATH = $(src)/../../../../../../base

ccflags-y += $(DEFINES) -I$(KBASE_PATH) -I$(KBASE_SRC_PATH) -I$(KBASE_PLATFORM_PATH) -I$(OSK_PATH) -I$(UMP_PATH)

obj-y := mali_kbase_platform.o mali_kbase_dvfs.o
