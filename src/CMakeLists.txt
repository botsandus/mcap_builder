add_library(mcap lib.cpp)

target_include_directories(mcap PUBLIC
  $<BUILD_INTERFACE:${MCAP_INCLUDE_DIR}>
  $<INSTALL_INTERFACE:include/>
)

set(DEPENDENCIES "")

find_package(lz4 QUIET)
if (${lz4_FOUND})
  message(STATUS "Found lz4 from ${lz4_DIR}")

  if(NOT TARGET LZ4::lz4 AND TARGET lz4_shared)
    add_library(LZ4::lz4 ALIAS lz4_shared)
  elseif(NOT TARGET LZ4::lz4 AND TARGET lz4)
    add_library(LZ4::lz4 ALIAS lz4)
  endif()

  list(APPEND DEPENDENCIES LZ4::lz4)
else()
  message(WARNING "Dependency LZ4 not found, disabling")
  target_compile_definitions(mcap PUBLIC "MCAP_COMPRESSION_NO_LZ4")
endif()

find_package(zstd QUIET)
if (${zstd_FOUND})
  message(STATUS "Found zstd from ${zstd_DIR}")
  if(NOT TARGET zstd::libzstd)
    if(TARGET zstd)
      add_library(zstd::libzstd ALIAS zstd)
    elseif(TARGET ZSTD::ZSTD)
      add_library(zstd::libzstd ALIAS ZSTD::ZSTD)
    else()
      message(WARNING "Zstd found but no imported target exists; creating our own zstd::libzstd target")
      add_library(zstd::libzstd UNKNOWN IMPORTED)
      set_target_properties(zstd::libzstd PROPERTIES
        IMPORTED_LOCATION "/usr/lib/x86_64-linux-gnu/libzstd.so"
        INTERFACE_INCLUDE_DIRECTORIES "/usr/include"
      )
    endif()
  endif()

  list(APPEND DEPENDENCIES zstd::libzstd)
else()
  message(WARNING "Dependency zstd not found, disabling")
  target_compile_definitions(mcap PUBLIC "MCAP_COMPRESSION_NO_ZSTD")
endif()

target_link_libraries(mcap PUBLIC ${DEPENDENCIES})
