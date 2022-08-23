⚠️ this document is a work in progress ⚠️

---

# Sanity Studio upgrade testing

When upgrading Sanity Studio it is important to check to make sure that everything is still working correctly.


## Checklist

1. Sanity Studio builds successfully
2. Sanity Studio loads successfully
3. Desk structure loads correctly (same as before upgrade)
4. Documents load correctly (check news, topic pages, routes)
	1. Can open an existing document
	2. Can edit an existing document
	3. Can save and publish an existing document
	4. Can create and publish a new document
	5. Can delete an existing document
6. Preview works correctly
7. Internationalization plugin works correctly
	1. Can create new translation
	2. Can switch between translations
	3. Can delete both single translation and both at the same time
8. Media plugin works correctly
	1. Tab loads as expected
	2. Can open an asset in the Media plugin
	3. Can select assets from Media plugin in drop-down select in a document
9. Color list plugin works correctly
	1. Can create component with color list plugin (background color)
	2. Can change color
	3. Correct color renders in web