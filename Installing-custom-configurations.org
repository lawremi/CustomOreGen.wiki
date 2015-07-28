The simplest way to installing configurations is to place the XML file(s) under the =custom= directory. All files in that directory will be loaded by default. Distributions override previous distributions of the same name, so files in the custom directory can in theory completely override built-in files. Do *NOT* modify any of the built-in files, since they will be replaced every time the mod loads, by default. If it is truly necessary to modify those files, keep reading.

The original mod never overwrote an existing config file. This requires user intervention for pushing updates to the standard configuration. While most mods merge new configuration options into old configs, this would be too complicated for our rich XML-based config files. Thus, we will now *overwrite default configs*, while still allowing for user customization. 

** Directory structure

All config files will now live under =CustomOreGen=. Here is the precise layout:
#+BEGIN_EXAMPLE
CustomOreGen/
CustomOreGen/CustomOreGen_Config_Default.xml
CustomOreGen/modules
CustomOreGen/modules/default
CustomOreGen/modules/default/MinecraftOres.xml
CustomOreGen/modules/default/Forestry.xml
CustomOreGen/modules/default/...
CustomOreGen/modules/custom
CustomOreGen/modules/custom/[MyOres.xml]
#+END_EXAMPLE
The =CustomOreGen_Config_Default.xml= file will be *replaced* every time the mod loads. Before modifying it, copy it to =CustomOreGen_Config.xml=. Much like before, there is a separate directory for standard and custom modules. However, the standard directory, =modules/default= is now repopulated every time the mod loads. The =modules/custom= directory is never touched; users may place any extra configurations there without worries.  To override a default config, it is necessary to change the import directives in =CustomOreGen_Config.xml=, which of course should be marked as *custom*.