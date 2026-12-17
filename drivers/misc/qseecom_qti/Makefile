# SPDX-License-Identifier: GPL-2.0-only
ssg := $(srctree)/$(src)/securemsm-kernel
ccflags-y += -I$(ssg) -I$(ssg)/linux -I$(ssg)/include/linux \
	     -I$(ssg)/include/uapi -I$(ssg)/include/uapi/linux
# the uapi headers announce their own deprecation; the vendor HALs still use them
ccflags-y += -Wno-\#pragma-messages

obj-y := qseecom_qti.o
qseecom_qti-y := securemsm-kernel/qseecom/qseecom.o
qseecom_qti-$(CONFIG_COMPAT) += securemsm-kernel/qseecom/qseecom_32bit_impl.o
