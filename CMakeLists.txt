cmake_minimum_required(VERSION 3.16)

project(titanium-installer VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(GNUInstallDirs)
include(CTest)

find_package(TitaniumToolkit REQUIRED)

add_subdirectory(common)
add_subdirectory(daemon)
add_subdirectory(src)

install(FILES data/logo.svg DESTINATION ${CMAKE_INSTALL_DATADIR}/titanium-installer)

titanium_add_translations(titanium-installer SOURCES src common
                          DESKTOP_FILES data/titanium-installer.desktop data/titanium-installer-autostart.desktop)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/titanium-installer.desktop DESTINATION ${CMAKE_INSTALL_DATADIR}/applications)
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/titanium-installer-autostart.desktop
        DESTINATION ${CMAKE_INSTALL_FULL_SYSCONFDIR}/xdg/autostart
        RENAME titanium-installer.desktop)

if(BUILD_TESTING)
    add_subdirectory(tests)
endif()
