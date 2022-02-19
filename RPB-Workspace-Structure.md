# RPB Workspace Structure

```
Root Dir
ㄴ gen - chat image metadata & images
   ㄴ <image_id>.png - chat image
   ㄴ <image_id>.png.json - metadata of the chat image
   ㄴ ...

ㄴ gen_cmd - custom model data files
   ㄴ <item_id> - like stick, debug_stick, carrot_on_the_stick
      ㄴ <custom_model_data>.json - the json file that name is the customModelData ID

ㄴ gen_texture - contents of this directory will copy into /assets/<namespace in rpb.json>/textures/

ㄴ res - the build result. it includes font mapping file.

ㄴ rpb.json - rpb configuration for the workspace directory
```

## Chat Image Example
```json
{
    "ascent": -14,
    "height": 8
}
```
*This likes the minecraft's bitmap font metadata*

## rpb.json example

```
namespace - pack namespace, if rpb.json not exists, defaults to "holoright"
```

```json
{
    "namespace": "holoright"
}
```