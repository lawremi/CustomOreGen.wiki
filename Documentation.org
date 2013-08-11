* Biome Sets

** Design
Currently, we can restrict distributions to specific biomes with the =<Biome>= tag. Specifying long lists of biomes becomes tedious, and we often need to rely on inheritance and in the worst case copy-and-paste. These lists grow very long when attempting to support mods that add biomes, such as Biomes o' Plenty. Currently, =<Biome>= matches multiple biomes through regular expression matching on the name. We propose to add two new element types: =<BiomeType>= (like =<Biome>= except it matches biome dictionary terms) and =<BiomeSet>=, a means of sharing a set of =<Biome>= elements across distributions. =<BiomeSet>= children would be =<Biome>=, =<BiomeType>= or other =<BiomeSet>= elements. Sets can be weighted, and the weight has a multiplicative effect on the weights of the set members. To apply a biome set to a distribution, add a =<BiomeSet>= element that inherits from an externally defined set, via the =inherits= attribute.

The =<Biome>= descriptor also has support for restricting by climate:
  - =minTemperature= / =maxTemperature= attributes bounding the temperature,
  - =minRainfall= / =maxRainfall= attributes bounding the rainfall.

We might add this in the future:
  - =minHeight= / =maxHeight= attributes bounding the height range (completely within).
  

** Examples

Assume we want to select only continental, non-mountainous biomes. We could list the types of biomes to include, as below:
#+BEGIN_EXAMPLE
<BiomeSet name="continental">
  <BiomeType name="forest"/>
  <BiomeType name="plains"/>
  <BiomeType name="desert"/>
  <BiomeType name="swamp"/>
  <BiomeType name="jungle"/>
  <BiomeType name="frozen"/>
  <BiomeType name="beach"/>
  <Biome name="river"/>
</BiomeSet>
#+END_EXAMPLE
Note that =river= is not a biome dictionary term, it is simply the name of the river biome. The =water= type would include ocean. It is unfortunate that there is no type distinguishing oceans from rivers. Also, the frozen ocean is included by the =frozen= type, but if we leave it off, we lose Ice Plains and Ice Mountains (why do these not use the =plains= and =mountains= terms?). 

So we need to exclude those.
#+BEGIN_EXAMPLE
<BiomeSet name='ocean'>
  <BiomeType name='water'/>
  <Biome name='river' weight='-1'/>
</BiomeSet>
<BiomeSet name="continental">
  <Biome name='.*'/>
  <BiomeSet inherits='ocean' weight='-1'/>
  <BiomeType name='mountain' weight='-1'/>
</BiomeSet>
#+END_EXAMPLE

To select a tropical (jungle?) biome, without relying on the sometimes ambiguous dictionary terms, we could select by the climate:
#+BEGIN_EXAMPLE
<Biome name='.*' minTemperature='1.2' minRainfail='0.9'/>
#+END_EXAMPLE