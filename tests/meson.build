test_c_args = [ wdk_all_c_args, '/WX' ]
test_link_args = [ wdk_all_link_args, '/WX' ]

if cc.get_id() == 'clang-cl'
    test_c_args += [
        '-Wno-ignored-pragmas',
        '-Wno-unused-but-set-variable',
        '-Wno-pragma-pack',
        '-Wno-unknown-pragmas',
        '-Wno-ignored-pragma-intrinsic',
        '-Wno-visibility',
        '-Wno-deprecated-declarations',
        '-Wno-microsoft-enum-forward-reference',
        '-Wno-microsoft-anon-tag',
        '-Wno-nonportable-include-path',
        '-Wno-switch',
    ]
elif cc.get_id() == 'msvc'
    test_c_args += wdk_opt_undocumented_msvc_c_args
endif

if get_option('wdf')
    test_c_args += '-DWDF'
endif

shared_library(
    'hello_world',
    files('hello_world.c'),
    c_args: test_c_args,
    link_args: test_link_args,
    include_directories: wdk_includes,
    name_suffix: 'sys',
    win_subsystem: 'NATIVE,"10.00"',
    override_options: [ 'c_winlibs=', 'b_pie=true' ],
)
