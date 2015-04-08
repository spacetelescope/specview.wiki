# Conceptual

## Data

### Hierarchy

* Data Container (QStandardItemModel)
  * Spectrum (SpectrumData)
    * Layer
      * Fitting Model

# Programmatic

Qt-based

* Data Container: ui.model.SpectrumDataTreeModel
  * Item: ui.qt.tree_items.SpectrumDataTreeItem
    * Layer Container: list
      * Layer: ui.qt.tree_items.LayerDataTreeItem
        * Model Container: list
          * Model: ui.qt.tree_items.ModelDataTreeItem