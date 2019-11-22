# API Doc

## Engine 
* Import Engine
``` Typescript
import { engine } from 'uiengine'
```

* Registers

A. Plugins
``` TypeScript
import * as plugins from './plugins';
// register plugin
engine.register.plugin.set(plugins);
// get plugins registered, if empty params given, get all
engine.register.plugin.get();
engine.register.plugin.get('plugin-id');
```
B. Listeners
``` TypeScript
import * as listeners from './configs';
// register listeners
engine.register.listener.set(listeners);
// get listeners are running
engine.register.listener.get();
engine.register.listener.get('listener-id');
```
C. Components
``` TypeScript
import * as listeners from './configs';
// register listeners
import * as components from './components';
// set engine config 
engine.register.components.set(components );
// get config
engine.register.component.get('my:Component');
```

D. Configs
``` TypeScript
import * as configs from './configs';
// set engine config 
engine.config(components);
engine.config.set(components);
// get config
engine.config.get('my:Component');
```

* Get Root UI Node
``` TypeScript
const rootNode = engine.ui.layout('layout_id').select()
```

* Active Layout

If the layout did not loaded, it will load first, active Layout will set default layout to the active one

_The Layout object same as ui.layout_

``` TypeScript
engine.ui.layout('layout_id').active();
// or
engine.ui.layout.active('layout_id');
```

* Replace Layout

Alias layout.active , replace Layout will also active the layout

``` TypeScript
// layout object could be a schema path or an object of ILayoutObject
engine.ui.layout('layout_id').replaceWith(layoutObject);
```

* Request 
1. An endpoint URL

``` TypeScript
// config Object is optional, please refer axios settings
// except get, post, put,  delete and other axios methods are avaliable
const promise = engine.request.get('/api/end/poing', configObject={});
promise.then((result) => {}).error(() => {});
```

2. An lineage domain like foo.bar

``` TypeScript
// config Object is optional, please refer axios settings
engine.request.get('foo.bar', configObject={});
promise.then((result) => {}).error(() => {});
```


## Node
Operate 3 types of node on UIEngine, UI Node(ui), Data Node(data), State Node(state)

Any UiNode update will rerender the UI

### UI

1. UINode
* Fetch a Node from current layout by UI Schema Props:
``` TypeScript
import { engine } from 'uiengine'
// given layout id 
const uiNode = engine.ui({id: "any_id_you_defined"}, 'layout_id');
// or don't given layout id, get the actived Layout
const uiNode = engine.ui({id: "any_id_you_defined"});
// or default layout
const uiNode = engine.ui.select({id: "any_id_you_defined"});
// or full lineage way
const uiNode = engine.ui.layout('layout-id').select({id: "any_id_you_defined"});
// or if you have a uiNode, want use the functional way to operate it
const newUiNode = engine.ui.select(uiNode)
```
* Switch working mode to : new | edit | view 
``` Typescript
// use standard working mode interface
uiNode.switchWorkingMode(workingMode: IWorkingMode)
// use mode, options
uiNode.switchWorkingMode('new', options)
```

* Delete a selected Node
``` Typescript
uiNode.delete()
```
* Update a selected Node's prop
``` Typescript
uiNode.update({propA: 1234, propB: 'abc'})
```

* Get properties by given name
``` Typescript
const error = uiNode.info('error');
// or
const error = uiNode.error
```
* Update/Replace a UINode with new schema
``` Typescript
uiNode.schema.update({component: 'antd:Input'})
```

* Update attached component
``` Typescript
uiNode.render();
```

* Node select function: parent
``` Typescript
// use schema prop selector: {propName: 'prop'} 
uiNode.parent({propName: 'prop'})
```

* Node select function: children
``` Typescript
// use schema prop selector: {propName: 'prop'} 
uiNode.children({propName: 'prop'})
```
* Node select function: siblings
``` Typescript
// use schema prop selector: {propName: 'prop'} 
uiNode.siblings({propName: 'prop'})
```
* Node select function: closest
``` Typescript
// use schema prop selector: {propName: 'prop'} 
uiNode.closest({propName: 'prop'})
```
2. UI Node Operations

After selected the collected UINode, you can use UINode properties and methods

3. UI Schema
Any Schema update will rerender the UI

* Fetch schema object
``` Typescript
const uiSchema = uiNode.schema;
```

* Update/Replace a UINode with new schema
``` Typescript
uiSchema.update({component: 'antd:Input', props:{ any: 'prop value'}})
```

* Update specific schema item, 
``` Typescript
uiSchema.component = 'antd:Input'
// or props
uiSchema.props.value = 'any value'
```


### Data
1. Data Node
* Fetch Data Node 
A. By UINode(recommend)
``` Typescript
const dataNode = uiNode.data;
```
B. By engine func
``` Typescript
import { engine } from 'uiengine'
// method 1:
const dataNode = engine.ui({id: 'any-id'}, 'layout_id').data;
// method 2: 
const dataNode = engine.ui.layout('layout_id').select({id: 'any-id'}).data;
// method 3:
const dataNode = engine.ui.select({id: 'any-id'}).data;
// if you have a dataNode, want use the functional way to operate it
const newDataNode = engine.ui.data(dataNode)
```
* Update Data Node, Component will be rerendered
``` Typescript
dataNode.update({datakey: 'value});
// or
dataNode.datakey= 'value';
```
* Delete the data
``` Typescript
dataNode.datakey.delete()
```

* Get Data Node info and sorting, this will rerender the referred UI Nodes
``` Typescript
const value = dataNode.datakey.sort('asc')
```

2. Data Pool

* Get the Pool
``` Typescript
const pool = engine.pool
```

* Get the Pool data
``` Typescript
// Get by domain name, 
const data = engine.pool('my:');
// or use domain:data
const data = engine.pool('my:foo.bar')
// Via domain func
const data = engine.domain('my').pool('foo.bar');
// sorting
const data = engine.domain('my').pool().sortBy({name: 'asc', host: 'desc'});
```

* Set data
``` Typescript
engine.domain('my').pool('foo.bar', value);
engine.pool('my:foo.bar').set(value);
```

### State
Readonly Node

* Fetch State Node 
A. By UINode(recommend)
``` Typescript
const stateNode = uiNode.state;
```
B. By state func
``` Typescript
import { engine } from 'uiengine'
// method 1:
const stateNode = engine.ui({id: 'any-id'}, 'layout_id').state;
// method 2: 
const stateNode = engine.ui.layout('layout_id').select({id: 'any-id'}).state;
// method 3:
const stateNode = engine.ui.select({id: 'any-id'}).state;
// if you have a stateNode, want use the functional way to operate it
const newStateNode = engine.ui.state(stateNode)
```

* Get State Node
``` Typescript
// Get visible
const visible = stateNode.visible
// Get disabled
const disabled = stateNode.disabled; 
// or other props generated by plugins
const propName= stateNode.propName; 
```

## Plugins

Plugin Object mounted under **en**, so we should import **en** first
``` Typescript
import { engine } from 'uiengine'
```
* Get plugins register info
``` Typescript
const name = engine.plugin('plugin_id').info('name');
// or 
const name = engine.plugin('plugin_id').info.name
```

* Get plugins params
``` Typescript
const key = engine.plugin('plugin_id').params.get('key')
// or 
const key = engine.plugin.params.key;
```

* Inject plugins with params
``` Typescript
en.plugin('plugin_id').params.set({key: 'value'});
// or 
engine.plugin('plugin_id').params.key = 'value';
```

* Inject a new plugin
``` Typescript
import {MyPlugin} from './plugins/MyPlugin'
engine.plugin('plugin_id').load(MyPlugin);
```
