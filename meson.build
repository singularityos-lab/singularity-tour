project('singularity-tour', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-tour"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep   = dependency('sit-1')
  gee_dep   = dependency('gee-0.8')
  pangocairo_dep = dependency('pangocairo')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  gnome = import('gnome')

  resources = gnome.compile_resources(
    'singularity-tour-resources',
    'resources/dev.sinty.tour.gresource.xml',
    source_dir: meson.current_source_dir() / 'data',
  )

  executable('singularity-tour',
    files('legacy/src/slides.vala', 'legacy/src/scene.vala', 'legacy/src/agent_setup.vala', 'legacy/src/window.vala', 'legacy/src/app.vala') + [resources],
    dependencies: [gtk_dep, gee_dep, pangocairo_dep, dependency('gio-unix-2.0'), dependency('json-glib-1.0'), libsingularity_dep, meson.get_compiler('c').find_library('m')],
    install: true
  )

  shared_module('singularity-tour-widget',
    files('legacy/tip_widget.vala'),
    dependencies: [gtk_dep, gee_dep, dependency('gio-unix-2.0'), libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )

  slides_test = executable('tour-test',
    files('legacy/src/slides.vala', 'legacy/tests/slides_test.vala'),
    dependencies: [gee_dep, dependency('gio-2.0')],
  )
  test('tour', slides_test,
    env: ['TOUR_FIXTURES=' + meson.current_source_dir() / 'legacy' / 'tests' / 'fixtures',
          'TOUR_SLIDES=' + meson.current_source_dir() / 'data' / 'slides']
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  headers = run_command('pkg-config', '--cflags-only-I', 'gobject-2.0',
    check: true).stdout().strip()
  build_env = environment()
  build_env.prepend('CPATH', headers.replace('-I', '').replace(' ', ':'))
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-tour', check: true)
  custom_target('singularity-tour',
    output: 'singularity-tour',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-tour',
              '--backend', 'llvm', '--native-link', 'sinty-system-core', '-o', '@OUTPUT@'],
    env: build_env,
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-tour',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

foundation_widget = get_option('foundation_widget')

if not get_option('legacy_vala') and foundation_widget == ''
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
  widget_bundle = custom_target('widget-bundle',
    output: 'widget-bundle',
    command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'widget',
              '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
    build_always_stale: true
  )
  custom_target('widget-module',
    input: widget_bundle,
    output: 'libsingularity-tour-widget.so',
    command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_tour_widget.so', '@OUTPUT@'],
    build_by_default: true,
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif not get_option('legacy_vala')
  install_data(foundation_widget,
    rename: 'libsingularity-tour-widget.so',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
endif

install_data('widget/dev.sinty.tour.tip-of-the-day.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

install_subdir('data/slides',
  install_dir: get_option('datadir') / 'singularity' / 'tour',
  strip_directory: true
)

install_data('data/dev.sinty.tour.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/dev.sinty.tour.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.tour.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
