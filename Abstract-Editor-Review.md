# Overview

This page clarifies changes done as a part of [Abstract Editor PR](https://github.com/jupyter/jupyterlab/pull/753). Changes are grouped by code modules and sorted in a way that modules discussed first can be reviewed without knowledge about following modules. It does not cover configuration files, examples and tests.

## editorwidget

This module does not have dependencies on any concrete editor.

It should be changed if:
- generic standalone editor widget logic is changed (decorators)
- application logic related to a standalone editor widget is changed (presenters)

### utils/utils.ts
This module should be moved to common module. It exports `PropertyObserver` that is responsible for management of a property providing signals. User code can provide `onConnect`, `onDisconnect` and `onChanged` callbacks which are called for new and old values when a property value is changed. It is a quite common pattern in the code base.

### view.ts
- export the abstract editor, utility interfaces, like `IPosition`, `IEditorModel`, `IEditorConfiguration`, and utility functions for them

### decorator.ts
- exports base decorators for the abstract editor (`EditorViewDecorator`) and widget (`EditorWidgetDecorator`) which should be subclassed by user code to implement generic editor widget logic

### widget.ts
- exports the editor widget interface
- exports the editor widget factor interface and token
- extracted synchronization between the editor and document context to the default standalone editor presenter
- extracted generic widget logic to the default standalone editor decorator 

### plugin.ts
- extracted the editor widget factory to widget.ts
- extracted the code mirror implementation of the editor widget factory to `codemirror/factory.ts`
- only generic commands, like 'close all editors', and menu items are provided by this plugin

### standalone
This modules provides an extension of the abstract editor for a editor that is responsible for management of the entire document.

#### view.ts
- exports the abstract standalone editor

#### presenter.ts
- exports the default standalone editor presenter (`StandaloneEditorPresenter`) that is responsible for synchronization between the editor and document context.

#### decorator.ts
- exports base decorators for the standalone view (`StandaloneEditorViewDecorator`) and widget (`StandaloneEditorWidgetDecorator`) which should be subclassed by user code to implement generic standalone editor widget logic
- export the default standalone editor widget decorator (`DefaultStandaloneEditorWidgetDecorator`) that applies JLab styles and recomputes a title of a widget node

#### widget.ts
- exports the standalone editor widget interface and utility functions to create a default decorator and presenter

## inspector

Changes for this module probably can be rolled back, i've tried to make it notebook unaware, so it can work with any editor, not sure whether it is worth to do.

### handler.ts
- remove dependencies from "notebook/cells" module

## codemirror

This module provides:
- the base code mirror editor widget
- the standalone code mirror editor widget
- the code mirror standalone editor widget factory

It should be changed only if code mirror related logic is changed.

### index.ts
- loadModeBy* functions return a promise to notify user code about a mode change

### widget.ts
- exports the base code mirror editor widget

### plugin.ts
- exports a plugin that provides the code mirror standalone editor widget factory

#### factory.ts
- exports the code mirror widget factory that is responsible for:
  - creation and tracking code mirror editor widgets
  - registering code mirror related commands
  - registering code mirror related editor menu items
- imports code mirror styles

### standalone
#### widget.ts
- exports the code mirror standalone editor widget

## console
### widget.ts
- refactoring to use the abstract editor API
- use an active editor (`IEditorView`) as an inspection source instead of a cell editor

## notebook
### cells
#### view.ts
- exports the abstract cell editor

#### presenter.ts
- exports the default cell editor presenter (`CellEditorPresenter`) that is responsible for:
  - synchronization between a cell editor and a cell model
  - computation of the edge location

#### decorator.ts
- exports base decorators for the cell editor view (`CellEditorViewDecorator`) and widget (`CellEditorWidgetDecorator`) which should be subclassed by user code to implement generic cell editor widget logic
- export the default cell editor widget decorator (`DefaultCellEditorWidgetDecorator`) that applies JLab styles

#### editor.ts
- exports the cell editor widget interface and utilities functions to create default decorator and presenter
- extracted an abstract cell editor interface to "view.ts"
- extracted a tab completion interface to "notebook/completion/view.ts", since it is up to the concrete editor to decide what completion widget to use

### completion
#### view.ts
- exported the abstract completable editor

#### model.ts
- added imports to 'view.ts'

#### editor.ts
- exports the completable editor widget interface

#### handler.ts
- the handler is activated only if a given widget is the completable editor widget

### notebook
#### actions.ts
- refactoring to use the abstract editor API

#### widget.ts
- added the generic notebook renderer and options for it
- refactoring to use the abstract cell editor API

#### panel.ts
- added the generic notebook panel renderer and options for it

#### widgetfactory.ts
- exports the notebook widget factory interface and token
- extracted the default notebook widget factory to "notebook/default/factory.ts" module

## tracker.ts
- this module is deleted and the notebook widget tracker moved to "notebook/notebook/widgetfactory.ts"

## plugin.ts
- the notebook widget factory is provided to the notebook plugin, to let other products modify the notebook
- extracted the inspector handling logic to the default notebook widget factory, since it is up to the notebook widget factory to decide whether the inspector should be used and when

### default
#### factory.ts
- exports the default notebook widget factory

#### plugin.ts
- exports a plugin that provides the default notebook widget factory

### codemirror
#### cells
##### editor.ts
- exports the code mirror cell editor widget
- pulled up logic to handle an editor model and an editor configuration to the base code mirror widget
- extracted computation of a edge location to the cell editor presenter
- pushed tab completion logic down to the completable code mirror cell editor 

##### widget.ts
- replaced editorInitializer with editorDecoratorProvider
- introduced presenterProvider, since some user code would like to reuse generic widget logic (decorators) but would like to replace or extend application logic (presenters) or vice versa

#### notebook
##### widget.ts
- deleted the code mirror notebook render, instead of the generic notebook render is used with code mirror specific options

##### panel.ts
- deleted the code mirror notebook panel render, instead of the generic notebook panel render is used with code mirror specific options

## jupyterlab
### index.js
- the default notebook widget factory provider is registered
- the code mirror editor widget factory provider is registered
