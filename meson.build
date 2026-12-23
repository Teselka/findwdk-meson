project(
    'findwdk',
    'c',
    license: 'MIT',
    meson_version: '>=1.2.0',
    version: '1.0.0',
)

fs = import('fs')
wdk_version = get_option('version')
cc = meson.get_compiler('c')

if build_machine.kernel() == 'nt'
    res = run_command('cmd', '/c', 'echo %WindowsSdkDir%', check: true)
    wdk_root = res.stdout().strip()
    assert(fs.is_dir(wdk_root), 'WDK root directory doesn\'t exist: @0@'.format(wdk_root))
else
    error('findwdk on non-nt build machine is not supported')
endif

wdk_include_root = wdk_root / 'Include'
assert(fs.is_dir(wdk_include_root), 'WDK include directory doesn\'t exist: @0@'.format(wdk_include_root))

check_include_dirs = [
    'shared/',
    'km/',
    'km/crt/'
]

# Find newest WDK version
if wdk_version == ''
    if build_machine.kernel() == 'nt'
        ls_res = run_command('cmd', '/c', 'dir /b /A:D %WDK_INCLUDE_ROOT%', 
            check: true,
            env: {
                'WDK_INCLUDE_ROOT': '"@0@"'.format(wdk_include_root)
            }
        )
    else
        ls_res = run_command('ls', '-A1', '$WDK_INCLUDE_ROOT',
            check: true,
            env: {
                'WDK_INCLUDE_ROOT': wdk_include_root
            }
        )
    endif

    _highest_ver = ''

    _lines = ls_res.stdout().splitlines()
    foreach _name : _lines
        if _name != '.' and _name != '..'
            _root = wdk_include_root / _name
            _checked = 0
            foreach dir : check_include_dirs
                if fs.is_dir(_root / dir)
                    _checked = _checked + 1
                endif
            endforeach

            if _checked == check_include_dirs.length()
                if _highest_ver != '' or _name.version_compare('>=@0@'.format(_highest_ver))
                    wdk_version = _name
                    wdk_version_root = _root
                    _highest_ver = _name
                endif
            endif
        endif
    endforeach

    if _highest_ver == ''
        message('WDK candidates: ', _lines)
        error('Failed to find newest WDK version')
    endif

    assert(_highest_ver != '', 'Failed to find newest WDK version')
else
    wdk_include_root = wdk_include_root / wdk_version
endif

wdk_c_args = []
if target_machine.cpu_family() == 'x86_64'
    wdk_platform = 'x64'
    wdk_c_args += [
        '-D_WIN64',
        '-D_AMD64_',
        '-DAMD64',
    ]
elif target_machine.cpu_family() == 'aarch64'
    wdk_platform = 'arm64'
    wdk_c_args += [
        '-D_WIN64',
        '-D_ARM64_',
        '-DARM64',
    ]
else
    error('Unsupported target WDK CPU family:', target_machine.cpu_family())
endif

target_os = get_option('target_os')
if target_os == 'win10'
    wdk_version_params = [ 0x0A000000, 1, 15, 0x0A00 ]
elif target_os == 'win8.1'
    wdk_version_params = [ 0x06030000, 1, 13, 0x0603 ]
elif target_os == 'win8'
    wdk_version_params = [ 0x06020000, 1, 11, 0x0602  ]
elif target_os == 'win7'
    wdk_version_params = [ 0x06010000, 1, 9, 0x0601 ]
elif target_os != 'custom' and target_os != 'latest'
    error('Unsupported target os:', target_os)
endif

if target_os != 'latest'
    if target_os != 'custom'
        wdk_ntddi_version = wdk_version_params[0]
        wdk_kmdf_version_major = wdk_version_params[1]
        wdk_kmdf_version_minor = wdk_version_params[2]
        wdk_winnt_version = wdk_version_params[3]

        if get_option('ntddi_version') != -1
            wdk_ntddi_version = get_option('ntddi_version')
        endif

        if get_option('kmdf_version_major') != -1
            wdk_kmdf_version_major = get_option('kmdf_version_major')
        endif

        if get_option('kmdf_version_minor') != -1
            wdk_kmdf_version_minor = get_option('kmdf_version_minor')
        endif

        if get_option('winnt_version') != -1
            wdk_winnt_version = get_option('winnt_version')
        endif
    else
        wdk_ntddi_version = get_option('ntddi_version')
        wdk_kmdf_version_major = get_option('kmdf_version_major')
        wdk_kmdf_version_minor = get_option('kmdf_version_minor')
        wdk_winnt_version = get_option('winnt_version')
        assert(wdk_ntddi_version != -1)
        assert(wdk_kmdf_version_major != -1)
        assert(wdk_kmdf_version_minor != -1)
        assert(wdk_winnt_version != -1)
    endif

    wdk_c_args += [
        f'-DNTDDI_VERSION=@wdk_ntddi_version@',
        f'-DKMDF_VERSION_MAJOR=@wdk_kmdf_version_major@',
        f'-DKMDF_VERSION_MINOR=@wdk_kmdf_version_minor@',
    ]

    wdk_c_args += [
        f'-D_WIN32_WINNT=@wdk_winnt_version@',
        f'-DWINVER=@wdk_winnt_version@',
    ]
endif

wdk_lib_paths = [
    wdk_root / 'Lib/' + wdk_version + '/km/' / wdk_platform + '/'
]

if get_option('wdf')
    wdk_lib_paths += wdk_root / f'Lib/wdf/kmdf/@wdk_platform@/@wdk_kmdf_version_major@.@wdk_kmdf_version_minor@/' 
endif

if cc.get_id() == 'msvc'
    wdk_c_args += '/KERNEL'
endif

wdk_opt_c_args = [
    '-DDEPRECATE_DDK_FUNCTIONS=1',
    '/FI', f'@wdk_version_root@/shared/warning.h',
]

if cc.get_id() == 'clang' or cc.get_id() == 'clang-cl'
    wdk_opt_c_args += '-winx64-eh-unwindv2'
endif

wdk_opt_undocumented_msvc_c_args = [
    '/d2epilogunwind',
    '/d1import_no_registry',
    '/d2AllowCompatibleILVersions',
    '/d2Zi+',
]

wdk_link_args = []
foreach path : wdk_lib_paths
    wdk_link_args += f'/LIBPATH:@path@'
endforeach

wdk_link_args += [
    '/DRIVER',
    '/MANIFEST:NO',
    '/MERGE:_TEXT=.text;_PAGE=PAGE',
    '/SECTION:INIT,d',
    '/NODEFAULTLIB',
]

wdk_opt_link_args = []

wdk_lib_names = [
    'ntoskrnl.lib',
    'hal.lib',
    'wmilib.lib',
]

wdk_includes = []
if get_option('wdf')
    wdk_includes += include_directories(wdk_include_root / f'wdf/kmdf/@wdk_kmdf_version_major@.@wdk_kmdf_version_minor@')
    wdk_lib_names += [
        'wdfldr.lib',
        'wdfdriverentry.lib'
    ]
    wdk_opt_link_args += '/ENTRY:FxDriverEntry'
else
    wdk_opt_link_args += '/ENTRY:DriverEntry'
endif

if target_os != 'latest'
    # Windows 8
    if wdk_ntddi_version >= 0x06020000
        wdk_lib_names += 'BufferOverflowFastFailK.lib'
    else
        wdk_lib_names += 'BufferOverflowK.lib'
    endif
else
    wdk_lib_names += 'BufferOverflowFastFailK.lib'
endif

foreach lib : wdk_lib_names
    wdk_link_args += lib
endforeach

wdk_all_c_args = wdk_c_args + wdk_opt_c_args
wdk_all_link_args = wdk_link_args + wdk_opt_link_args

foreach dir : check_include_dirs
    wdk_includes += include_directories(wdk_version_root / dir)
endforeach

if get_option('tests')
    subdir('tests')
endif

summary({
    'Version': wdk_version,
    'WDK Root': wdk_root,
    'WDK Version Root': wdk_version_root,
    'Lib Paths': wdk_lib_paths
})
