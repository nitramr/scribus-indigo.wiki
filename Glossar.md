**A FILL**
* is a visual decoration that can be applied to an object;
* covers the entire AREA of an object;
* may or may not be named.

**A SOLID FILL**
* is a FILL that uses a single COLOUR.

**A GRADIENT FILL**
* is a FILL that uses a GRADIENT. 

**A PATTERN FILL**
* is a FILL that uses a PATTERN.

**A LINE**
* is a set of POINTs;
* has a starting POINT;
* has an ending POINT;
* may or may not be a closed construction.

**A STROKE (replacement for Line Style?)**
* is a visual decoration that can be applied to an object;
* is used to describe how a LINE looks (this needs to be defined much better);
* may or may not be named.

**A SOLID STROKE**
* is a STROKE that uses a single COLOUR.

**A GRADIENT STROKE**
* is a STROKE that uses a GRADIENT.

**A PATTERN STROKE**
* is a STROKE that uses a PATTERN (these were in 1.5.0, no idea if they're still in there).

**Global Colour Sets**
* are a set of named Global Colours;
* are self-contained files;
* are supplied with Scribus as resources;
* are not related to any specific document;
* cannot be editable by the user.

**Global Colours**
* are named colours;
* are defined in Global Colour Sets;
* can be imported from a Global Colour Set into a Document Colour Set as a Document Colour;
* cannot be editable by the user.

**Document Colour Sets**
* are a set of named Document Colours;
* are defined in a Document;
* are only available for use within that Document;
* can be editable by the user.

**Document Colours**
* are named colours;
* are defined in Document Colour Sets;
* can be imported into other Documents;
* can be editable by the user.

**Local Colours**
* are not named colours;
* are defined in the object to which they are applied;
* can be converted to a Document Colour;
* can be editable by the user.

**Documents**
* are SLA files containing a user document;
* have only one Document Colour Set.

**Document Windows**
* contain a visual representation of a user document including rulers.

**Scribus Main Window**
* contains one or more Document Windows;
* also contains the toolbars.

**Dialogs**
* are single self-contained windows which Scribus can display separate from the Scribus Main Window and Document Windows.

**Modal Dialogs**
* are Dialogs that do not change the document contents or appearance until the action has been either confirmed or cancelled by the user;
* disappear upon confirmation or cancellation by the user.

**Palettes**
* are Dialogs where the action of the user is immediately reflected in the document window;
* are non-modal, meaning that they persist on screen until the user specifically closes them.