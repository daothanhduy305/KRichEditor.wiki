# Welcome to the KRichEditor wiki!

## Install

Add to root Gradle:

    allprojects {
      repositories {
          google()
          jcenter()
          ...
          maven { url 'http://dl.bintray.com/ebolo/ebolo-oss' }
          ...
      }
    }

Gradle:

    implementation 'com.ebolo:krichtexteditor:0.0.1'

## Features

- Bold
- Italic
- Underline
- Strike-through
- Heading 1
- Heading 2
- Heading 3
- Heading 4
- Heading 5
- Heading 6
- Paragraph
- Quote
- Ordered List
- Unordered List
- Code
- Horizontal Rule
- Link
- Image
- Justify Center
- Justify Full
- Justify Left
- Justify Right
- Subscript
- Superscript
- Font Name
- Font Size
- Indent
- Outdent
- Undo
- Redo

## Usage

Kotlin simple - simply initialize this from any Context:

    val editorFragment = kRichEditorFragment()

Kotlin advanced - you can customize it, too:

    val editorFragment = kRichEditorFragment {
        // Customization block
    }
        
## Customizations

- To change activated/deactivated state colors:

        formatButtonActivatedColor = R.color.customActivatedColor
        formatButtonDeactivatedColor = R.color.customDeactivatedColor
        
- ...more to come...
