<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [@drorgl/progress](#drorglprogress)
  - [Installation](#installation)
  - [Usage](#usage)
    - [Options](#options)
    - [Tokens](#tokens)
    - [Custom Tokens](#custom-tokens)
  - [Examples](#examples)
    - [Download](#download)
    - [Interrupt](#interrupt)
  - [License](#license)
- [Classes](#classes)
  - [Class: ProgressBar](#class-progressbar)
    - [Hierarchy](#hierarchy)
    - [Index](#index)
    - [Constructors](#constructors)
    - [Properties](#properties)
    - [Methods](#methods)
- [@drorgl/progress](#drorglprogress-1)
  - [Index](#index-1)
    - [Modules](#modules)
- [Interfaces](#interfaces)
  - [Interface: IProgressBarOptions](#interface-iprogressbaroptions)
    - [Hierarchy](#hierarchy-1)
    - [Index](#index-2)
    - [Properties](#properties-1)
  - [Interface: ITokens](#interface-itokens)
    - [Hierarchy](#hierarchy-2)
    - [Indexable](#indexable)
- [Modules](#modules-1)
  - [Module: "node-progress"](#module-node-progress)
    - [Index](#index-3)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


<a name="readmemd"></a>

[@drorgl/progress](#readmemd) › [Globals](#globalsmd)

# @drorgl/progress

Flexible ascii progress bar.

## Installation

```bash
$ npm install @drorgl/progress
```

## Usage

First we create a `ProgressBar`, giving it a format string
as well as the `total`, telling the progress bar when it will
be considered complete. After that all we need to do is `tick()` appropriately.

```typescript
import ProgressBar from "@drorgl/progress";

var bar = new ProgressBar(':bar', { total: 10 });
var timer = setInterval(() =>{
  bar.tick();
  if (bar.complete) {
    console.log('\ncomplete\n');
    clearInterval(timer);
  }
}, 100);
```

### Options

These are keys in the options object you can pass to the progress bar along with
`total` as seen in the example above.

- `curr` current completed index
- `total` total number of ticks to complete
- `width` the displayed width of the progress bar defaulting to total
- `stream` the output stream defaulting to stderr
- `head` head character defaulting to complete character
- `complete` completion character defaulting to "="
- `incomplete` incomplete character defaulting to "-"
- `renderThrottle` minimum time between updates in milliseconds defaulting to 16
- `clear` option to clear the bar on completion defaulting to false
- `callback` optional function to call when the progress bar completes

### Tokens

These are tokens you can use in the format of your progress bar.

 - `:bar` the progress bar itself
 - `:current` current tick number
 - `:currentKMG` current tick number in KMG format
 - `:currentBKMG` current tick number in KMG bytes format
 - `:total` total ticks
 - `:totalKMG` total ticks in KMG format
 - `:totalBKMG` total ticks in KMG bytes format
 - `:elapsed` time elapsed in seconds
 - `:elapsedShort` time elapsed in short dhms format
 - `:elapsedFull` time elapsed in long dhms format
 - `:percent` completion percentage
 - `:eta` eta in seconds
 - `:etaShort` eta in short dhms format
 - `:etaFull` eta in long dhms format
 - `:rate` rate of ticks per second
 - `:rateKMG` rate of ticks per second in KMG format
 - `:rateBKMG` rate of ticks per second in KMG bytes format

### Custom Tokens

You can define custom tokens by adding a `{'name': value}` object parameter to your method (`tick()`, `update()`, etc.) calls.

```typescript
var bar = new ProgressBar(':current: :token1 :token2', { total: 3 })
bar.tick({
  'token1': "Hello",
  'token2': "World!\n"
})
bar.tick(2, {
  'token1': "Goodbye",
  'token2': "World!"
})
```
The above example would result in the output below.

```
1: Hello World!
3: Goodbye World!
```

## Examples

### Download

In our download example each tick has a variable influence, so we pass the chunk
length which adjusts the progress bar appropriately relative to the total
length.

```javascript
import ProgressBar from "progress";
import https from "https";

var req = https.request({
  host: 'download.github.com',
  port: 443,
  path: '/visionmedia-node-jscoverage-0d4608a.zip'
});

req.on('response', function(res){
  var len = parseInt(res.headers['content-length'], 10);

  console.log();
  var bar = new ProgressBar('  downloading [:bar] :rate/bps :percent :etas', {
    complete: '=',
    incomplete: ' ',
    width: 20,
    total: len
  });

  res.on('data', function (chunk) {
    bar.tick(chunk.length);
  });

  res.on('end', function () {
    console.log('\n');
  });
});

req.end();
```

The above example result in a progress bar like the one below.

```
downloading [=====             ] 39/bps 29% 3.7s
```

### Interrupt

To display a message during progress bar execution, use `interrupt()`
```typescript
import ProgressBar from "progress";

var bar = new ProgressBar(':bar :current/:total', { total: 10 });
var timer = setInterval(function () {
  bar.tick();
  if (bar.complete) {
    clearInterval(timer);
  } else if (bar.curr === 5) {
      bar.interrupt('this message appears above the progress bar\ncurrent progress is ' + bar.curr + '/' + bar.total);
  }
}, 1000);
```

You can see more examples in the `examples` folder.

## License

MIT

# Classes


<a name="classes_node_progress_progressbarmd"></a>

[@drorgl/progress](#readmemd) › [Globals](#globalsmd) › ["node-progress"](#modules_node_progress_md) › [ProgressBar](#classes_node_progress_progressbarmd)

## Class: ProgressBar

Initialize a `ProgressBar` with the given `fmt` string and `options` or
`total`.

Tokens:

  - `:bar` the progress bar itself
  - `:current` current tick number
  - `:currentKMG` current tick number in KMG format
  - `:currentBKMG` current tick number in KMG bytes format
  - `:total` total ticks
	 - `:totalKMG` total ticks in KMG format
	 - `:totalBKMG` total ticks in KMG bytes format
  - `:elapsed` time elapsed in seconds
  - `:elapsedShort` time elapsed in short dhms format
  - `:elapsedFull` time elapsed in long dhms format
  - `:percent` completion percentage
  - `:eta` eta in seconds
  - `:etaShort` eta in short dhms format
  - `:etaFull` eta in long dhms format
  - `:rate` rate of ticks per second
  - `:rateKMG` rate of ticks per second in KMG format
  - `:rateBKMG` rate of ticks per second in KMG bytes format

**`param`** 

**`param`** or total

**`api`** public

### Hierarchy

* **ProgressBar**

### Index

#### Constructors

* [constructor](#constructor)

#### Properties

* [callback](#callback)
* [chars](#chars)
* [clear](#clear)
* [complete](#complete)
* [curr](#curr)
* [fmt](#fmt)
* [lastDraw](#lastdraw)
* [lastRender](#lastrender)
* [renderThrottle](#renderthrottle)
* [start](#start)
* [stream](#stream)
* [tokens](#tokens)
* [total](#total)
* [width](#width)

#### Methods

* [interrupt](#interrupt)
* [render](#render)
* [terminate](#terminate)
* [tick](#tick)
* [update](#update)

### Constructors

####  constructor

\+ **new ProgressBar**(`fmt`: string, `options`: number | [IProgressBarOptions](#interfaces_node_progress_iprogressbaroptionsmd)): *[ProgressBar](#classes_node_progress_progressbarmd)*

*Defined in [node-progress.ts:146](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L146)*

**Parameters:**

Name | Type |
------ | ------ |
`fmt` | string |
`options` | number &#124; [IProgressBarOptions](#interfaces_node_progress_iprogressbaroptionsmd) |

**Returns:** *[ProgressBar](#classes_node_progress_progressbarmd)*

### Properties

####  callback

• **callback**: *function*

*Defined in [node-progress.ts:141](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L141)*

##### Type declaration:

▸ (`pb`: [ProgressBar](#classes_node_progress_progressbarmd)): *void*

**Parameters:**

Name | Type |
------ | ------ |
`pb` | [ProgressBar](#classes_node_progress_progressbarmd) |

___

####  chars

• **chars**: *object*

*Defined in [node-progress.ts:144](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L144)*

##### Type declaration:

* **complete**: *string*

* **head**: *string*

* **incomplete**: *string*

___

####  clear

• **clear**: *boolean*

*Defined in [node-progress.ts:138](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L138)*

___

####  complete

• **complete**: *boolean*

*Defined in [node-progress.ts:146](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L146)*

___

####  curr

• **curr**: *number*

*Defined in [node-progress.ts:135](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L135)*

___

####  fmt

• **fmt**: *string*

*Defined in [node-progress.ts:134](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L134)*

___

####  lastDraw

• **lastDraw**: *string*

*Defined in [node-progress.ts:143](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L143)*

___

####  lastRender

• **lastRender**: *number*

*Defined in [node-progress.ts:140](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L140)*

___

####  renderThrottle

• **renderThrottle**: *number*

*Defined in [node-progress.ts:139](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L139)*

___

####  start

• **start**: *Date*

*Defined in [node-progress.ts:145](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L145)*

___

####  stream

• **stream**: *WriteStream*

*Defined in [node-progress.ts:133](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L133)*

___

####  tokens

• **tokens**: *[ITokens](#interfaces_node_progress_itokensmd)*

*Defined in [node-progress.ts:142](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L142)*

___

####  total

• **total**: *number*

*Defined in [node-progress.ts:136](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L136)*

___

####  width

• **width**: *number*

*Defined in [node-progress.ts:137](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L137)*

### Methods

####  interrupt

▸ **interrupt**(`message`: string): *void*

*Defined in [node-progress.ts:336](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L336)*

"interrupt" the progress bar and write a message above it.

**`api`** public

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`message` | string | The message to write. |

**Returns:** *void*

___

####  render

▸ **render**(`tokens?`: [ITokens](#interfaces_node_progress_itokensmd), `force?`: boolean): *void*

*Defined in [node-progress.ts:226](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L226)*

Method to render the progress bar with optional `tokens` to place in the
progress bar's `fmt` field.

**`api`** public

**Parameters:**

Name | Type |
------ | ------ |
`tokens?` | [ITokens](#interfaces_node_progress_itokensmd) |
`force?` | boolean |

**Returns:** *void*

___

####  terminate

▸ **terminate**(): *void*

*Defined in [node-progress.ts:355](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L355)*

Terminates a progress bar.

**`api`** public

**Returns:** *void*

___

####  tick

▸ **tick**(`len?`: number | [ITokens](#interfaces_node_progress_itokensmd), `tokens?`: [ITokens](#interfaces_node_progress_itokensmd)): *void*

*Defined in [node-progress.ts:191](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L191)*

"tick" the progress bar with optional `len` and optional `tokens`.

**`api`** public

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`len?` | number &#124; [ITokens](#interfaces_node_progress_itokensmd) | or tokens |
`tokens?` | [ITokens](#interfaces_node_progress_itokensmd) | - |

**Returns:** *void*

___

####  update

▸ **update**(`ratio`: number, `tokens?`: [ITokens](#interfaces_node_progress_itokensmd)): *void*

*Defined in [node-progress.ts:323](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L323)*

"update" the progress bar to represent an exact percentage.
The ratio (between 0 and 1) specified will be multiplied by `total` and
floored, representing the closest available "tick." For example, if a
progress bar has a length of 3 and `update(0.5)` is called, the progress
will be set to 1.

A ratio of 0.5 will attempt to set the progress to halfway.

**`api`** public

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`ratio` | number | The ratio (between 0 and 1 inclusive) to set the   overall completion to. |
`tokens?` | [ITokens](#interfaces_node_progress_itokensmd) | - |

**Returns:** *void*


<a name="globalsmd"></a>

[@drorgl/progress](#readmemd) › [Globals](#globalsmd)

# @drorgl/progress

## Index

### Modules

* ["node-progress"](#modules_node_progress_md)

# Interfaces


<a name="interfaces_node_progress_iprogressbaroptionsmd"></a>

[@drorgl/progress](#readmemd) › [Globals](#globalsmd) › ["node-progress"](#modules_node_progress_md) › [IProgressBarOptions](#interfaces_node_progress_iprogressbaroptionsmd)

## Interface: IProgressBarOptions

ProgressBar Options

**`export`** 

**`interface`** IProgressBarOptions

### Hierarchy

* **IProgressBarOptions**

### Index

#### Properties

* [callback](#optional-callback)
* [clear](#optional-clear)
* [complete](#optional-complete)
* [curr](#optional-curr)
* [head](#optional-head)
* [incomplete](#optional-incomplete)
* [renderThrottle](#optional-renderthrottle)
* [stream](#optional-stream)
* [total](#optional-total)
* [width](#optional-width)

### Properties

#### `Optional` callback

• **callback**? : *function*

*Defined in [node-progress.ts:93](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L93)*

optional function to call when the progress bar completes

**`memberof`** IProgressBarOptions

##### Type declaration:

▸ (`pb`: [ProgressBar](#classes_node_progress_progressbarmd)): *void*

**Parameters:**

Name | Type |
------ | ------ |
`pb` | [ProgressBar](#classes_node_progress_progressbarmd) |

___

#### `Optional` clear

• **clear**? : *boolean*

*Defined in [node-progress.ts:101](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L101)*

will clear the progress bar upon termination

**`memberof`** IProgressBarOptions

___

#### `Optional` complete

• **complete**? : *string*

*Defined in [node-progress.ts:70](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L70)*

completion character defaulting to "="

**`memberof`** IProgressBarOptions

___

#### `Optional` curr

• **curr**? : *number*

*Defined in [node-progress.ts:30](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L30)*

current completed index

**`memberof`** IProgressBarOptions

___

#### `Optional` head

• **head**? : *string*

*Defined in [node-progress.ts:62](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L62)*

head character defaulting to complete character

**`memberof`** IProgressBarOptions

___

#### `Optional` incomplete

• **incomplete**? : *string*

*Defined in [node-progress.ts:78](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L78)*

incomplete character defaulting to "-"

**`memberof`** IProgressBarOptions

___

#### `Optional` renderThrottle

• **renderThrottle**? : *number*

*Defined in [node-progress.ts:86](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L86)*

minimum time between updates in milliseconds defaulting to 16

**`memberof`** IProgressBarOptions

___

#### `Optional` stream

• **stream**? : *WriteStream*

*Defined in [node-progress.ts:54](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L54)*

the output stream defaulting to stderr

**`memberof`** IProgressBarOptions

___

#### `Optional` total

• **total**? : *number*

*Defined in [node-progress.ts:38](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L38)*

total number of ticks to complete

**`memberof`** IProgressBarOptions

___

#### `Optional` width

• **width**? : *number*

*Defined in [node-progress.ts:46](https://github.com/drorgl/node-progress/blob/cdfaf10/src/node-progress.ts#L46)*

the displayed width of the progress bar defaulting to total

**`memberof`** IProgressBarOptions


<a name="interfaces_node_progress_itokensmd"></a>

[@drorgl/progress](#readmemd) › [Globals](#globalsmd) › ["node-progress"](#modules_node_progress_md) › [ITokens](#interfaces_node_progress_itokensmd)

## Interface: ITokens

### Hierarchy

* **ITokens**

### Indexable

* \[ **key**: *string*\]: string | number

# Modules


<a name="modules_node_progress_md"></a>

[@drorgl/progress](#readmemd) › [Globals](#globalsmd) › ["node-progress"](#modules_node_progress_md)

## Module: "node-progress"

### Index

#### Classes

* [ProgressBar](#classes_node_progress_progressbarmd)

#### Interfaces

* [IProgressBarOptions](#interfaces_node_progress_iprogressbaroptionsmd)
* [ITokens](#interfaces_node_progress_itokensmd)


<a name="single-pagemd"></a>

