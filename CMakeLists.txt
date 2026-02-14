project(pyxel-modifier VERSION 0.1.0 LANGUAGES C CXX)

include()

add_executable(pyxel-modifier pyxel-modifier.cpp)
ser_property(TARGET pyxel-modifier PROPERTY CXX_STANDARD 17)
