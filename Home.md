## Information for other modders

### Presets
To include a preset with your mod, save a preset in-game with the layout set up to include your mod's features and copy it from your `Config\RimHUD\Presets` to your mod's `RimHUD\Presets` folder. This will be automatically detected and added to RimHUD's built-in presets.

### Widgets
~~For best results, use Harmony to postfix `IntegrationManager.Compatibility.EarlyInitialization`.
In your postfix, call `RegisterThirdPartyWidget(string id, string label, Func<Pawn, BaseWidget> getter)`
where `id` is a unique name for your widget
and `label` which is the name for the widget as seen by the user
finally `getter` is a function that will be called everytime RimHUD is ready to draw the widget, in which a `Pawn` variable will be provided and a `Interface.Hud.Widgets.IWidget` will be expected in return. An `IWidget` will need to provide a widget `Height` and a `bool Draw(Rect rect)` method, with the returning bool reporting whether the widget was drawn or not.~~

Custom widget system will be changing.