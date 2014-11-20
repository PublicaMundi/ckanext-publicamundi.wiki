## When a publisher is logged in the portal
* At all pages, its full name is shown in two lines because apparently its field is not long enough

## When a publisher creates a dataset
* **On Resources**:
 * CSS problem: When a user uses tab to navigate between the elements of a form, elements (e.g.) appear with the original ckan css. E.g. the "Update dataset" button.
 * We require from the publisher to explicitly state the nature of the resource (vector/raster) and to state its format. The first requirement is redundant since it can be inferred by the second one (the resource format statement).
 * The 'development.ini' file must have all popular resource formats.
 * There is naturally an upload size limit. What are the alternatives we provide the publishers to upload a big size resource?
 * **On recline**: 
   * When a CSV data resource has big size (e.g. over 5Mb) recline gives us the following error: "_Could not load preview: DataProxy returned an error (Request Error: Backend did not respond after 10 seconds)_"
    * Currently recline accepts only commas as delimiters. We have to be able to select the delimiter.

* **On Metadata**:
 * **On tags/keywords**: There are two kind of keywords a publisher can add to a dataset:
    * Free text keywords/tags
    * Keywords from dictionaries

    Currently, for the INSPIRE case, the publisher has to enter the free tags at the 1st step (at the basic fields) and the dictionary keywords at the 3rd one (on “keywords” tab). This is counter intuitive with the traditional online INSPIRE Metadata Editor where all tags/keywords are created in the same 'tab' in one step. To change it there are four options:
    * Provide all input in basic fields, and give hint on “keywords” tab
    * just rename label at basic fields to "keywords"
    * move basic field into “keywords” tab
    * input at “keywords” tab, view-only at basic fields 

 * **On keywords' dictionaries**: Keywords in the drop down lists should be alphabetically sorted

 * **On temporal extent**: Could we use a different calendar allowing as to move through years instead of the current one allowing us to move through months? Sometimes a publisher must add datasets dating back to 2010 or earlier

* **Adding a dataset to a group**: This currently, can only be done in a second step after a dataset is published (through the dataset view forms). Can we copy the "add to group" functionality to the "basic fields" of the "create dataset form"?