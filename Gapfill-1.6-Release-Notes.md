When show answers is selected in the quiz the correct answer will be displayed within the question delimiters, so if 
the correct answer is [cat] and you enter[dog] the answer will show dog [cat] (with dog in red followed b

Version 1.5 introduced a setting to allow gaps to be set to a fixed size, measured as the size of the largest gap. It was noticed that if the | operator was used the size was calculated as all words within the braces rather than the size of the largest word. This has been fixed so that the size of a gap such as [cat|tiger] will be the width of tiger not cat|tiger, i.e. 5 not 9
