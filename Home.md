Welcome to the Ghostreader Guide!

Parameters
-

* `{{ selection.raw }}` – Whatever text was selected, focused, or highlighted when you invoked Ghostreader.
* `{{ selection.sentence }}` – If you had less than a sentence selected (eg just a word), this will expand to the surrounding sentence.
* `{{ selection.paragraph }}` – If you had less than a paragraph selected (eg just a sentence), this will expand to the surrounding paragraph.
* `{{ document.content }}` – The full content of the document.
* `{{ document.title }}` – The title of the document.

Examples 🤔
-

* What is the definition of `{{ selection.raw }}`?
* What is the definition of "`{{ selection.raw }}`" as used in the sentence "`{{ selection.sentence }}`"?