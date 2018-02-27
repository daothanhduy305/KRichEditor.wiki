
## Kotlin api: Customizations

- To change activated/deactivated state colors:

        buttonActivatedColorId = R.color.customActivatedColor
        buttonDeactivatedColorId = R.color.customDeactivatedColor

- To set placeholder string:

        placeHolder = "New cool text..."

- To set image action (on image button clicked if enabled):

        imageButtonAction = {
            // Do your stuffs here (start image picker)
        }

- To disable toolbar:

        showToolbar = false

- To customize toolbar layout:

        buttonsLayout = listOf(
            EditorButton.UNDO,
            EditorButton.REDO,
            EditorButton.IMAGE,
            ...
        )

- To set custom actions after the editor finished loading

        onInitialized = {
            // Do your stuffs here (e.g: save/load)
        }

- ...more to come...