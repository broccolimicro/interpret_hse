# This module is included by the Bok root build.
set(sources
    interpret_hse/export_astg.cpp
    interpret_hse/export_chp.cpp
    interpret_hse/export_cli.cpp
    interpret_hse/export_cog.cpp
    interpret_hse/export_dot.cpp
    interpret_hse/import_astg.cpp
    interpret_hse/import_chp.cpp
    interpret_hse/import_cog.cpp
    interpret_hse/import_dot.cpp
    interpret_hse/import_expr.cpp
)
add_library(bok_interpret_hse STATIC ${sources})
target_include_directories(bok_interpret_hse PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_interpret_hse PUBLIC bok_interpret_boolean bok_parse_expression bok_parse_bok bok_parse_dot bok_parse_cog bok_parse_astg bok_parse_chp bok_petri bok_hse bok_boolean bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources
        tests/helpers.cpp
        tests/import_chp_test.cpp
        tests/import_cog_test.cpp
    )
    if(test_sources)
        add_executable(bok_interpret_hse_test ${test_sources})
        target_include_directories(bok_interpret_hse_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_interpret_hse_test PRIVATE bok_interpret_hse bok_hse bok_petri bok_interpret_boolean bok_parse_dot bok_parse_cog bok_parse_astg bok_parse_chp bok_boolean bok_parse_bok bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME interpret_hse COMMAND bok_interpret_hse_test)
    endif()
endif()
