# Actor components disappearing when resetting the editor

I'm not sure what causes this issue. The only thing I've found that works for me the following:
1. Re-add the components to the blueprints
2. Duplicate the blueprint
3. Replace all usage of the old blueprint with the new one

There's also variety of things to try, this seems to be a known issue with the live-coding in particular:

- [UE5 Blueprint reset and requires code compile](https://www.reddit.com/r/unrealengine/comments/uagkhc/ue5_blueprint_reset_and_requires_code_compile/?utm_source=share&utm_medium=web2x&context=3)