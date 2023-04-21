Plugin consists of two main packages `core` and `gui`. The `core` packafe contains classes which do all the work related to the server interaction and data parsing. While `gui` package, as the name suggests, is responsible for plugin user interface.

## `core` package

There are several modules in the package:
* `data_classes`
* `data_parser_task`
* `data_registry`
* `file_downloader_task`
* `settings_registry`
* `utils`

The `data_classes` module defines all data classes used to represent data catalog items: datasets and collection. These classes are mostly data classes and are used mainly to store various information extracted from the server reply.

The `data_parser_task` module implements a background process which parses server replies in JSONAPI format, constructs corresponding objects defined in the `data_classes` module and stores them for further use. In the end this background process produces datasets and collections dictionaries where key is an object id and value is an instance of the corresponding data class.

The `data_registry` module is responsible for data processing. When plugin starts registry object constructs requests and starts a background process (defined in the `file_downloader_task` module) to fetch data from the server. When all data are fetched, registry starts another background process (defined in the `data_parser_task` module) to parse server reply. Finally, when all data are ready, it notifies GUI that it should refresh itself using new data.

The `file_downloader_task` module implements a background process which fetches data from the server by sending a network request to the API endpoint.

The `settings_registry` module contains a class to read and write plugin settings.

The `utils` module contains various utility functions.

## `gui` package

There are several modules in the package:
- `dataset_item_model`
- `dataset_treeview`
- `details_dialog`
- `dock_widget`
- `options_widget`

The `dataset_item_model` module implements model classes used for storing data catalog items (datasets and collections). The model defines an interface that is used by the view (defined in the `dataset_treeview` module). Implementation is based on the "model/view" architecture used in the Qt library.

The `dataset_treeview` module implements a tree view class used for displaying data catalog items (datasets and collections). The view shows data from the model (defined in the `dataset_item_model` module) as items in a hierarchical list. Implementation is based in the "model/view" architecture used in the Qt library.

The `details_dialog` module implements a dialog used to display detailed information about catalog items (datasets and collections).

The `dock_widget` module implements a dockable widget contaning a data catalog tree (defined in the `dataset_treeview` module).

The `options_widget` module implements a plugin settings page which is accessible from the "Settings → Options" menu and used to configure plugin's behaviour. The `settings_registry` module is responsible for reading and saving settings.