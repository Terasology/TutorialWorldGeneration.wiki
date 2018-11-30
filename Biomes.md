Biomes in Terasology represent region-specific world metadata of sorts. They
can be used in runtime as means of scheduling music to play/mobs to spawn/
selecting color of unicorns/whatever to fit the surroundings, and thus 
improving player experience (you don't want whales to spawn in every pond).
Biomes can also be used as sorts of additional data used when generating
worlds, for instance to help you decide which kind of flowers to spawn where.
Please note, that unlike in minecraft, biomes can be set on per-block basis,
meaning you can have different biomes at different heights within the same 
`xz` coordinate. Also note, that unlike Terraria, biomes are set during world 
generation and not computed on the run from surrounding blocks, meaning you 
have to update block's biome manually if you ever find it necessary to. In 
this tutorial, we will set up our world with three different biomes: `Land`, 
`Water`, and `Sky` (the latest starting at 10 blocks above terrain and 
spanning the whole rest of the world).  
To get started, first create the biomes themselves. Biomes are easiest created
as different values of enum, so let's do just that!
```java
public enum TutorialBiome implements Biome {
    LAND, WATER, SKY;
    
    @Override
    public String getId() {
        return null;
    }
    
    @Override
    public String getName() {
        return null;
    }
}
```
You already got two methods required by the `Biome` interface, what should
those return? By checking their documentation in your IDE you can see that
`getId()` should return the gestalt-style unique ID of your biome, including
the module-name, and `getName()` ought return human-friendly name of the
biome. The simplest and proven way of implementing those methods is thus:
```java
public enum TutorialBiome implements Biome {
    LAND("Land"), WATER("Water"), SKY("Sky");

    TutorialBiome(String name) {
        this.name = name;
    }

    private final String name;

    @Override
    public String getId() {
        return "TutorialWorldGeneration:" + this.toString();
    }

    @Override
    public String getName() {
        return name;
    }
}
```
Now that you have created the biomes, you also need to register them with the
engine. That is, quite non-intuitively, done by creating the following class:
> Note: You don't have to do anything with the class, register it anywhere or
anything like that. It just has to _exist_.
```java
public class TutorialBiomes implements BiomeRegistrator {
    @Override
    public void registerBiomes(BiomeRegistry registry) {
        for (TutorialBiome biome : TutorialBiome.values()) {
            registry.registerBiome(biome);
        }
    }
}
```
Now that you have the biomes all set up and ready to use, you can finally get
to the last step, populating the world with the biomes. You do this as you
would populate the world with blocks, by creating a new rasterizer. For the
behaviour as used by this tutorial, the rasterizer can look like this:
```java
@Requires({@Facet(SeaLevelFacet.class), @Facet(SurfaceHeightFacet.class)})
public class BiomeRasterizer implements WorldRasterizer {
    @Override
    public void initialize() { }

    @Override
    public void generateChunk(CoreChunk chunk, Region chunkRegion) {
        SurfaceHeightFacet surfaceHeightFacet = chunkRegion.getFacet(SurfaceHeightFacet.class);
        SeaLevelFacet seaLevelFacet = chunkRegion.getFacet(SeaLevelFacet.class);
        for (Vector3i position : chunkRegion.getRegion()) {
            if (position.y > Math.max(seaLevelFacet.getSeaLevel(), surfaceHeightFacet.getWorld(position.x, position.z)) + 10) {
                chunk.setBiome(ChunkMath.calcBlockPos(position), TutorialBiome.SKY);
            } else if (surfaceHeightFacet.getWorld(position.x, position.z) + 1 > seaLevelFacet.getSeaLevel()) {
                chunk.setBiome(ChunkMath.calcBlockPos(position), TutorialBiome.LAND);
            }
            else {
                chunk.setBiome(ChunkMath.calcBlockPos(position), TutorialBiome.WATER);
            }
        }
    }
}
```
You can of course also create a 2d/3d `Facet`, it's respective `FacetProvider`
and do lots of more interesting things with designating biomes, but after
going through this tutorial, you should already have high enough grasp of the
principles used when dealing with biomes to figure that out by yourself.
