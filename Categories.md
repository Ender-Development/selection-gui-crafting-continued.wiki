To get started, you first need to create a Category. Categories are the actual GUI "window" that is opened when a trigger item/block is clicked.

# Creating a Category
Start with:

`mods.selectionguicrafting.category.categoryBuilder()`

## Category ID

`.id(string)`

Every category needs a unique ID, no matter what. This is also how you link recipes to a category. Example:
```
mods.selectionguicrafting.category.categoryBuilder()
.id("category_flint")
```

## Category Trigger
.trigger(Crafttweaker IItemStack)
