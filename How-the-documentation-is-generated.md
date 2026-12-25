# Initial creation

The original/commented files are in the `doc-src` directory.
JSduck is required to generate the documentation

Install ruby 2.7.6 and jsduck : <br>
<i>an old version of ruby is required, please follow the instructions on https://gist.github.com/defaye/47aa2ca29b17e8ec6315c0bc3118abcf then install jsduck</i>

    sudo $HOME/.rbenv/versions/2.7.6/bin/gem install jsduck -- --with-cflags="-Wno-error=implicit-int -Wno-error=implicit-function-declaration"

Check install :
 
    $HOME/.rbenv/versions/2.7.6/bin/jsduck --version

To generate the documentation, the steps are quite simple : 

    cd doc-src
    rm -rf /tmp/docbuild
    mkdir -p /tmp/docbuild/docs
    $HOME/.rbenv/versions/2.7.6/bin/jsduck syno/ --output /tmp/docbuild/docs --welcome=welcome_page.html --guides=guides.json
    tar -czf ../docs/synoextjsdocs.tar.gz -C /tmp/docbuild docs

The documentation is now generated and archived in synoextjsdocs.tar.gz 

# How JSDuck builds a component page: the SYNO.ux.Button example

JSDuck reads all the files in `syno/` and merges their `/** ... */` comments, following the `@extends` tags.

The Synology component is documented in `syno/scripts/ext-3.4/ux/ux-all.js`:

```js
/**
 * @class SYNO.ux.Button
 * @extends Ext.Button
 * Simple Button class
 * @xtype syno_button
 */
```

Its parent is documented in `syno/scripts/ext-3.4/src/widgets/Button.js`:

```js
/**
 * @class Ext.Button
 * @extends Ext.BoxComponent
 */
```

The generated `SYNO.ux.Button` page therefore contains its own documentation, plus the members inherited from the whole chain:

`SYNO.ux.Button` → `Ext.Button` → `Ext.BoxComponent` → `Ext.Component` → `Ext.util.Observable`

So only the Synology-specific part needs to be written in `ux-all.js`. If a parent class is not in `syno/`, JSDuck displays a warning and its members are missing.

# Documentation structure

- `doc-src/` : folder containing the source of the documentation (`syno/`, `guides/`, `guides.json`, `welcome_page.html`), not included in the release archive
- `docs/synoextjsdocs.tar.gz` : archive with folder "docs" only containing the documentation generated

# How the documentation is enriched

The steps to enrich the API documentation is as below : 
- If possible, before enriching the documentation, the SimpleExtJSApp application will be updated to contain the additional GUI component
- Add comments for the desired DSM component in the corresponding source file in the "doc-src/syno" directory 
- Check whether this component extends an ExtJS 3.4 component
- If so, copy the corresponding ExtJS 3.4 source file from the "src/" directory of the ExtJS 3.4.1 distribution (not included in this repository) to the "doc-src/syno/scripts/ext-3.4/src/" directory, keeping the same directory structure
- Follow the next steps described in "how the documentation is generated"
- Commit both the sources in "doc-src/" and the updated "docs/synoextjsdocs.tar.gz"

That's it ! <br>

> **Note about ExtJS 3.4.1**
> The ExtJS 3.4.1 distribution is no longer included in the repository nor in the releases after v0.74. It is only needed to copy a new parent class. You can extract it from the v0.74 tag:
>
> ```
> git fetch --tags
> mkdir -p ~/ext-3.4.1
> git show v0.74:docs/synoextjsdocs-source.tar.gz | tar -xz -C ~/ext-3.4.1 --strip-components=2 --exclude='._*' SynoExtJSDocs/ext-3.4.1
> ```
>
> The parent classes are then in `~/ext-3.4.1/src/`.

# Examples

Below are examples of comments added which will be used during the documentation generation : <br>

From syno/scripts/ext-3.4/ux/ux-all.js : 

```javascript
/**
 * @class SYNO.ux.Button
 * @extends Ext.Button
 * Simple Button class
 * @xtype syno_button
 *
 */

```

From syno/scripts/ext-3.4/src/data/Store.js : 

```javascript
/**
 * @class Ext.data.Store
 * @extends Ext.util.Observable
 * <p>The Store class encapsulates a client side cache of {@link Ext.data.Record Record}
 * objects which provide input data for Components such as the {@link Ext.grid.GridPanel GridPanel},
 * the {@link Ext.form.ComboBox ComboBox}, or the {@link Ext.DataView DataView}.</p>
 * <p><u>Retrieving Data</u></p>
 * <p>A Store object may access a data object using:<div class="mdetail-params"><ul>
 * <li>{@link #proxy configured implementation} of {@link Ext.data.DataProxy DataProxy}</li>
 * <li>{@link #data} to automatically pass in data</li>
 * <li>{@link #loadData} to manually pass in data</li>
 * </ul></div></p>
 * <p><u>Reading Data</u></p>
 * <p>A Store object has no inherent knowledge of the format of the data object (it could be
 * an Array, XML, or JSON). A Store object uses an appropriate {@link #reader configured implementation}
 * of a {@link Ext.data.DataReader DataReader} to create {@link Ext.data.Record Record} instances from the data
 * object.</p>
 * <p><u>Store Types</u></p>
 * <p>There are several implementations of Store available which are customized for use with
 * a specific DataReader implementation.  Here is an example using an ArrayStore which implicitly
 * creates a reader commensurate to an Array data object.</p>
 * <pre><code>
var myStore = new Ext.data.ArrayStore({
    fields: ['fullname', 'first'],
    idIndex: 0 // id for each record will be the first element
});
 * </code></pre>
 * <p>For custom implementations create a basic {@link Ext.data.Store} configured as needed:</p>
 * <pre><code>
*/
```

Documentation generated : 

![image](https://github.com/DigitalBox98/SimpleExtJSApp/assets/57635141/991e1f1d-2538-406b-9f0c-a3cb6b4d9cc2)

