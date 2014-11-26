* **On Resources**:
 * Preview is not working for the following formats: PDF, GML, XLSX, ODS
 * For some CKAN's resource format icons do not appear(e.g. KML)
   * The reason is that the path to the gis icon file '_gis-resources-sprite-icons.png_' is wrong: It is the '...//:version:2014-11-14T11:12:24/:bundle:css/img/gis-resources-sprite-icons.png' path instead of the correct '.../:version:2014-11-14T11:12:24/img/gis-resources-sprite-icons.png'
 * If a resource name is too long it gets overlapped by its action buttons on the dataset view page

[See the "bathing-water-quality-2013" example](http://catalog.dev.publicamundi.eu/dataset/bathing-water-quality-2013)


* **On Datasets**:
 * When browsing to resource pages, the paths can be quite long and the the blue path bar at the top cannot accommodate them properly. E.g. see [this example](http://catalog.dev.publicamundi.eu/dataset/bathing-water-quality-2013/resource/924bd1a2-da22-48ec-ab5e-5be585f0d5be?inner_span=True).
 * Regarding the "Download as" button the css should dictate that the arrow of the drop down part should change color as well on hover (probably class .caret has to be updated)


* **On Group/Organization menus**: Maybe groups and organizations should be sorted by the number of dataset the contain (bigger groups/organizations top)
