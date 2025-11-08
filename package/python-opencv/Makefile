include $(TOPDIR)/rules.mk

PKG_NAME:=python-opencv
PKG_VERSION:=4.6.0
PKG_RELEASE:=1

PKG_SOURCE:=opencv-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/opencv/opencv/archive/refs/tags/$(PKG_VERSION).tar.gz?
PKG_HASH:=1ec1cba65f9f20fe5a41fda1586e01c70ea0c9a6d7b67c9e13edf0cfe2239277
PKG_BUILD_DIR:=$(BUILD_DIR)/opencv-$(PKG_VERSION)
PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1
PKG_ASLR_PIE_REGULAR:=1
PKG_CHECK_FORMAT_SECURITY:=0

CMAKE_BINARY_SUBDIR:=build

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/libopencv
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=OpenCV (Open Source Computer Vision Library)  
  URL:=https://opencv.org/
  DEPENDS:=+libstdcpp +zlib +libjpeg-turbo +libpng +libwebp +openblas +libatomic
  ABI_VERSION:=406
  PROVIDES:=libopencv_calib3d.so.406 libopencv_core.so.406 libopencv_features2d.so.406 libopencv_flann.so.406 libopencv_imgcodecs.so.406 libopencv_imgproc.so.406 libopencv_ml.so.406 libopencv_objdetect.so.406 libopencv_photo.so.406 libopencv_video.so.406
endef

define Package/libopencv/description
  OpenCV (Open Source Computer Vision Library) is a library of programming
  functions mainly aimed at real-time computer vision.
endef

define Package/python3-opencv
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=OpenCV Python bindings
  URL:=https://opencv.org/
  DEPENDS:=+python3 +python3-numpy +libopencv +libatomic
  VARIANT:=python3
endef

define Package/python3-opencv/description
  OpenCV (Open Source Computer Vision Library) Python 3 bindings.
  This is a computer vision library with Python bindings.
endef

PYTHON3_PKG_SETUP:=0
TARGET_LDFLAGS += -latomic
DISABLE_NLS:=

CMAKE_OPTIONS += \
	-DCMAKE_BUILD_TYPE=Release \
	-DBUILD_SHARED_LIBS=ON \
	-DBUILD_STATIC_LIBS=OFF \
	-DWITH_EIGEN=OFF \
	-DWITH_FFMPEG=OFF \
	-DWITH_GSTREAMER=OFF \
	-DWITH_GTK=OFF \
	-DWITH_IPP=OFF \
	-DWITH_JASPER=OFF \
	-DWITH_JPEG=ON \
	-DWITH_OPENEXR=OFF \
	-DWITH_OPENGL=OFF \
	-DWITH_PNG=ON \
	-DWITH_PVAPI=OFF \
	-DWITH_QT=OFF \
	-DWITH_TBB=OFF \
	-DWITH_TIFF=OFF \
	-DWITH_UNICAP=OFF \
	-DWITH_V4L=OFF \
	-DWITH_VTK=OFF \
	-DWITH_WEBP=ON \
	-DWITH_XINE=OFF \
	-DBUILD_opencv_apps=OFF \
	-DBUILD_opencv_calib3d=ON \
	-DBUILD_opencv_contrib=OFF \
	-DBUILD_opencv_core=ON \
	-DBUILD_opencv_dnn=OFF \
	-DBUILD_opencv_features2d=ON \
	-DBUILD_opencv_flann=ON \
	-DBUILD_opencv_gapi=OFF \
	-DBUILD_opencv_gpu=OFF \
	-DBUILD_opencv_highgui=OFF \
	-DBUILD_opencv_imgcodecs=ON \
	-DBUILD_opencv_imgproc=ON \
	-DBUILD_opencv_legacy=OFF \
	-DBUILD_opencv_ml=ON \
	-DBUILD_opencv_objdetect=ON \
	-DBUILD_opencv_ocl=OFF \
	-DBUILD_opencv_photo=ON \
	-DBUILD_opencv_python3=ON \
	-DBUILD_opencv_stitching=OFF \
	-DBUILD_opencv_superres=OFF \
	-DBUILD_opencv_ts=OFF \
	-DBUILD_opencv_video=ON \
	-DBUILD_opencv_videoio=OFF \
	-DBUILD_opencv_videostab=OFF \
	-DBUILD_EXAMPLES=OFF \
	-DBUILD_PACKAGE=OFF \
	-DBUILD_PERF_TESTS=OFF \
	-DBUILD_TESTS=OFF \
	-DCMAKE_SKIP_RPATH=ON \
	-DPYTHON3_EXECUTABLE=$(STAGING_DIR_HOSTPKG)/bin/python3 \
	-DPYTHON3_INCLUDE_DIR=$(STAGING_DIR)/usr/include/python3.11 \
	-DPYTHON3_LIBRARY=$(STAGING_DIR)/usr/lib/libpython3.11.so \
	-DPYTHON3_NUMPY_INCLUDE_DIRS=$(STAGING_DIR)/root-rockchip/usr/lib/python3.11/site-packages/numpy/_core/include \
	-DOPENCV_SKIP_PYTHON_LOADER=ON

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/opencv4
	$(CP) $(PKG_INSTALL_DIR)/usr/include/opencv4/* $(1)/usr/include/opencv4/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/*.so* $(1)/usr/lib/
	if [ -d "$(PKG_INSTALL_DIR)/usr/lib/pkgconfig" ]; then \
		$(INSTALL_DIR) $(1)/usr/lib/pkgconfig; \
		$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/*.pc $(1)/usr/lib/pkgconfig/; \
	fi
endef

define Package/libopencv/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libopencv_*.so.4.6.0 $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libopencv_*.so.406 $(1)/usr/lib/
endef

define Package/python3-opencv/install
	$(INSTALL_DIR) $(1)/usr/lib/python3.11/site-packages
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/python3.11/site-packages/cv2.cpython-311-aarch64-linux-gnu.so $(1)/usr/lib/python3.11/site-packages/
endef

$(eval $(call BuildPackage,libopencv))
$(eval $(call BuildPackage,python3-opencv))
