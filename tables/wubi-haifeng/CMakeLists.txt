# wubi-haifeng
# wubi-haifeng86 and wubi-haifeng98 are generated from the master tables of the
# Haifeng Wubi project (https://github.com/haifengwubi/haifengwubi) by its
# tools/hfwb.py; please send changes to the tables there.

MAKE_TABLE_SOURCE_TXT(${CMAKE_CURRENT_BINARY_DIR}/wubi-haifeng86.txt
    ${CMAKE_SOURCE_DIR}/tables/wubi-haifeng/wubi-haifeng86.head
    ${CMAKE_SOURCE_DIR}/tables/wubi-haifeng/wubi-haifeng86.UTF-8
    ${CMAKE_SOURCE_DIR}/tables/wubi-haifeng/wubi-haifeng86.tail)
MAKE_TABLE_SOURCE_TXT(${CMAKE_CURRENT_BINARY_DIR}/wubi-haifeng98.txt
    ${CMAKE_SOURCE_DIR}/tables/wubi-haifeng/wubi-haifeng98.head
    ${CMAKE_SOURCE_DIR}/tables/wubi-haifeng/wubi-haifeng98.UTF-8
    ${CMAKE_SOURCE_DIR}/tables/wubi-haifeng/wubi-haifeng98.tail)
CONVERT_DB(wubi-haifeng
    "${CMAKE_CURRENT_BINARY_DIR}/wubi-haifeng86.txt"
    "${CMAKE_CURRENT_BINARY_DIR}/wubi-haifeng98.txt")

SET(WUBI_HAIFENG_DOC_DIR "${DOC_INSTALL_DIRECTORY}/wubi-haifeng")
INSTALL(FILES ${CMAKE_CURRENT_SOURCE_DIR}/COPYING ${CMAKE_CURRENT_SOURCE_DIR}/README
    DESTINATION ${WUBI_HAIFENG_DOC_DIR})
