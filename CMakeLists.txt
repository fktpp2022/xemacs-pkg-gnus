# gnus - The Gnus Newsreader and Mailreader.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-gnus VERSION 2.07 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_gnus "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

# ELCS uses $(wildcard lisp/*.el) minus DONTCOMPILE in original Makefile
file(GLOB _el_files "${CMAKE_CURRENT_SOURCE_DIR}/lisp/*.el")
list(FILTER _el_files EXCLUDE REGEX "(auto-autoloads|custom-load|custom-defines|_pkg)\\.el$")
list(FILTER _el_files EXCLUDE REGEX "dgnushack-xemacs\\.el$")
list(FILTER _el_files EXCLUDE REGEX "dgnushack\\.el$")
list(FILTER _el_files EXCLUDE REGEX "lpath\\.el$")
list(FILTER _el_files EXCLUDE REGEX "gpg\\.el$")
list(FILTER _el_files EXCLUDE REGEX "gpg-ring\\.el$")
set(_elcs "")
foreach(_f ${_el_files})
  get_filename_component(_name "${_f}" NAME)
  string(REGEX REPLACE "\\.el$" ".elc" _elc "${_name}")
  list(APPEND _elcs "${_elc}")
endforeach()

file(GLOB _sound_au "${CMAKE_CURRENT_SOURCE_DIR}/etc/sounds/*.au")
file(GLOB _sound_wav "${CMAKE_CURRENT_SOURCE_DIR}/etc/sounds/*.wav")
file(GLOB _smilies_xpm "${CMAKE_CURRENT_SOURCE_DIR}/etc/smilies/*.xpm")
file(GLOB _smilies_xbm "${CMAKE_CURRENT_SOURCE_DIR}/etc/smilies/*.xbm")
file(GLOB _gnus_pxm "${CMAKE_CURRENT_SOURCE_DIR}/etc/gnus/*.ppm"
                     "${CMAKE_CURRENT_SOURCE_DIR}/etc/gnus/*.xpm"
                     "${CMAKE_CURRENT_SOURCE_DIR}/etc/gnus/*.pbm")

xemacs_add_package(
  NAME gnus
  VERSION 2.07
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES mail-lib xemacs-base eterm sh-script net-utils os-utils dired
    mh-e sieve ps-print w3 pgg mailcrypt ecrypto sasl
  MAINTAINER "Henry S. Thompson <ht@inf.ed.ac.uk>"
  AUTHOR_VERSION 5.10.10

  ELCS ${_elcs}

  AUTOLOAD_PATH lisp

  PRELOADS -l dgnushack-xemacs.el -l lpath.el

  EXPLICIT_DOCS texi/message.texi texi/gnus.texi texi/emacs-mime.texi

  DATA_FILES ${_sound_au} ${_sound_wav}
  DATA_DEST "sounds"
  DATA_1_FILES etc/smilies/README ${_smilies_xpm} ${_smilies_xbm}
  DATA_1_DEST "smilies"
  DATA_2_FILES etc/gnus/GNUS-README etc/gnus/README etc/gnus/README2
    etc/gnus/README3 ${_gnus_pxm} etc/gnus/x-splash
  DATA_2_DEST "gnus"
  DATA_3_FILES etc/gnus-tut.txt
  DATA_3_DEST "gnus"
)
