- if you have questions on how something would work the USF way, raise an issue
- i'll try to add more questions

# Does it make sense to reuse ViewModels to share behavior?

No.You might be tempted to use multiple VMs for the same screen, this is not a good idea as there can be view-state update collisions from different VM.

# Does it make sense to have single ViewState vs break it into multiple parts

Either option would work. My personal preference is to keep the ViewState so simple, where you can look at the property members and tell what's happening.

# Does it make sense to use some kind of LCE (loading, content, error) pattern?

It's up to you. My personal preference is not to have this but rather capture that more directly in the ViewState class.

# My ViewModel is starting to get really big for complicated screens?!

If you add a feature, or make a changes to an existing screen using the USF pattern, you're typically only working with one "strand" in the USF pipeline thread. So even if your class is big, the scope of changes you make is isolated. So personally, I don't have any qualms with the ViewModel going big, since most people would be dealing (typically) with different strands of the USFM thread.

That being said, you should leverage the `UseCase` pattern to reuse functionality that might otherwise make your `eventToResult` functions long.

# How do i use a UseCase?

# Why do i need LocalState?
_requires separate page_.

# is this used in production anywhere?
- point to examples
- Sample Android app
- Sample iOS app

