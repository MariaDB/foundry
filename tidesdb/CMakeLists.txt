if (CMAKE_VERSION VERSION_LESS 3.18)
  return()
endif()
ExternalProject_Add(tidesdb
  GIT_REPOSITORY https://github.com/tidesdb/tidesql
  GIT_TAG 36db63076c3bb6c08729a0571eab4589a09dacf4 # https://github.com/tidesdb/tidesql/commit/36db63076c3bb6c08729a0571eab4589a09dacf4
  INSTALL_COMMAND ""
  CMAKE_ARGS ${CMAKE_ARGS}
)
