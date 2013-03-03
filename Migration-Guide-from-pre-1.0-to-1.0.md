This document what user should change in their program when migrating rythm engine from pre 1.0 (all version before rythm-engine-1.0-b3, or before Feb-2013) to 1.0R

### Terms

1. JavaExtension now called Transformer

### API

1. `RythmEngine.registerJavaExtension(IJavaExtension extension)` -> `registerTranformer(Class<?> transformerClass)`. Check API for `com.greenlaw110.rythm.extension.Transformer`
1. `RythmEngine.registerTemplateClassEnhancer` -> replaced by `codegen.byte_code_enhancer.impl` configuration
1. `RythmEngine.registerGlobalImportProvider` -> replaced by `codegen.source_code_enhancer.impl` configuration
1. `RythmEngine.registerListener` -> replaced by `render.listener.impl` configuration
1. `RythmEngine.noFileWrite` -> `RythmEngine.conf().disableFileWrite()`
1. `ExtensionManager.registerUserDefinedParsers` -> 

### Template

All template should be able to use without change.


### Configuration changes

Configuration item names are changed a lot 

General rules change:

1. the `rythm.` prefix has be removed from all configuration items. i.e. `rythm.xxx` -> `xxx`
1. for all items with `enabled` suffix, you can also use `disabled` suffix, the value will be inverted

Individual items change:

1. `rythm.disableBuildInTemplateLang` -> `built_in.template_lang.enabled` (value inverse)
1. `rythm.disableBuiltInJavaExtensions` -> `built_in.transformer.enabled`
1. `rythm.cache.service` -> `cache.service.impl`
1. `cache.enabled` -> `cache.enabled` (not changed)
1. `rythm.cache.durationParser` -> `cache.duration_parser.impl`
1. `rythm.cache.prodOnly` -> `cache.prod_only.enabled`
1. `rythm.compactOutput` -> `codegen.compact.enabled`
1. `rythm.implicitRenderArgProvider` -> `codegen.source_code_enhancer.impl`
1. `rythm.defLang` -> `default.template_lang.impl`
1. `rythm.cache.defaultTTL` -> `default.cache_ttl`
1. `rythm.mode` -> `engine.mode`
1. `rythm.classLoader.parent` -> `engine.class_loader.parent.impl`
1. `rythm.classLoader.byteCodeHelper` -> `engine.class_loader.bytecode_helper.impl`
1. `rythm.loadPreCompiled` -> `engine.load_precompiled.enabled`
1. `rythm.playHost` -> `engine.playframework.enabled`
1. `rythm.noFileWrite` -> `engine.file_write.enabled` (value inversed)
1. `rythm.pluginVersion` -> `engine.plugin.version`
1. `rythm.enableJavaExtensions` -> `feature.transformer.enabled`
1. `rythm.enableTypeInference` -> `feature.type_inference.enabled`
1. `rythm.enableSmartEscape` -> `feature.smart_escape.enabled`
1. `rythm.enableNaturalTemplate` -> `feature.natural_template.enabled`
1. `rythm.root` -> `home.template`
1. `rythm.tmpDir` -> `home.tmp`
1. `rythm.preCompiled.root` -> `home.precompiled`
1. `rythm.logger.enabled` -> `log.enabled`
1. `rythm.recordJavaSourceOnError` -> `log.source.java.enabled`
1. `rythm.recordTemplateSourceOnError` -> `log.source.template.enabled`
1. `rythm.recordJavaSourceOnRuntimeError` -> `log.source.java.enabled`
1. `rythm.recordTemplateSourceOnRuntimeError` -> `log.source.template.enabled`
1. `rythm.logRenderTime` -> `log.time.render.enabled`
1. `rythm.logger.factory` -> `log.factory.impl`
1. `rythm.resource.loader` -> `resource.loader.impl`
1. `rythm.securityManager` -> `sandbox.security_manager.impl`
1. `rythm.timeout` -> `sandbox.timeout`
1. `rythm.pool.size` -> `sandbox.pool.size`
1. `rythm.restrictedClasses` -> `sandbox.restricted_classes`

New configuration:

1. `render.listener.impl`: implementation of IRythmListener

Removed configuration:

1. `rythm.logSourceInfoOnRuntimeError`: source code will not be shown at prod mode. And only error relevant source code will be displayed in the error message
1. `rythm.resource.refreshOnRender`: resource is refreshed when running in dev mode, no refresh on prod mode
1. `rythm.classLoader.hotswapAgent`: hotswap agent is not very useful and is removed