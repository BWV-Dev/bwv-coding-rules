# Case Studies for web programming


## Table of Contents

[**1. The event does not load jQuery in HTML** ](#1-the-event-does-not-load-jquery-in-html)

[**2. Use CSS class define styles to handle events in javascript**](#2-use-css-class-define-styles-to-handle-events-in-javascript)

[**3. Error when use event document.ready() and window.onload()**](#3-error-when-use-event-documentready-and-windowonload)

[**4. Use jQuery.fn.extend namespace**](#4-use-jqueryfnextend-namespace)

[**5. Should avoid using duplicate class/ID html attribute**](#5-should-avoid-using-duplicate-classid-html-attribute)

[**6. Handle default when the get value does not exist in the database**](#6-handle-default-when-the-get-value-does-not-exist-in-the-database)

[**7. Duplicate Vue instances after upgrading Nuxt**](#7-duplicate-vue-instances-after-upgrading-nuxt)

[**8. Confirm the data loading strategy for screens with large data**](#8-confirm-the-data-loading-strategy-for-screens-with-large-data)

[**9. Manage transaction ownership and rollback**](#9-manage-transaction-ownership-and-rollback)

<br>

## 1. The event does not load jQuery in HTML

<table>
<tr id="1">

<td width="5%">

**1.1**
</td>
<td width="50%">

Inline event should not be used in HTML </td>
<td width="45%">

```dart
// Bad
<img id="imgLogo" width="300px"
  src="imageUrl" onload="$('#title').show()" >

<h1 id="title" style="display: none;">
  Show on the title image
</h1>

// Good 👍 
//file .html
<img id="imgLogo" src="imageUrl" width="300px">
<h1 id="title" style="display: none;">
  Show on the title image
</h1>

//file .js
$('#imgLogo').on('load', function() {
  $('#title').show();
});
```

</td>
</tr>

</table>

<br>

## 2. Use CSS class define styles to handle events in javascript

<table>
<tr id="2">
<td width="5%" >

**2.1**
</td>
<td width="50%">

Can use some other selector to declare event if necessary, such as: data-* , class, id. However, if this class also has an event assignment in the javascript file then you must name such as: 'js-{{class}}' </td>
<td width="45%">

```dart
// file .html
<img class="js-pointer-item" src="image" width="300px">
<h1 class="pointer-item">pointer item test</h1>

// file .js
$('.js-pointer-item').click(function() {
  window.open('https://www.google.com/', '_blank');
});
```


</td>
</tr>

</table>

<br>

## 3. Error when use event document.ready() and window.onload()

<table>
<tr id="3">
<td width="5%" >

**3.1**
</td>
<td width="50%">

Only one event type document.ready() or window.onload() can be used in a page. If the case loads all the content, use window.onload(). However, it is recommended to use a document.ready method because this method can be used in many js files embedded in a page. If you need to wait for an element to finish loading, you can use the following </td>
<td width="45%">

```dart
  $(document).ready(function() {
      $('img').on('load', function() {
        $('#title').show();
      })
  });
```

</td>
</tr>

</table>

<br>

## 4. Use jQuery.fn.extend namespace

<table>
<tr id="4">
<td width="5%" >

**4.1**
</td>
<td width="50%">

Should use jQuery.fn.extend namespace to avoid calling functions with the same name in different javascript file </td>
<td width="45%">

```dart
// Bad
// file test1.js
function test() {
  return 'test1';
}

// file test2.js
function test() {
  return 'test2';
}

// file test3.js
$(document).ready(function() {
   test(); // 'test2'
});

// Good 👍 
// file test1.js
jQuery.fn.extend({
  test1: {
    test: function () {
      return 'test1';
    }
  }
});

// file test2.js
jQuery.fn.extend({
  test2: {
    test: function () {
      return 'test2';
    }
  }
});

// file test3.js
$(document).ready(function() {
  $.fn.test1.test(); // 'test1'
  $.fn.test2.test(); // 'test2'
});
```

</td>
</tr>

</table>
<br>

## 5. Should avoid using duplicate class/ID html attribute

<table>
<tr id="5.1">
<td width="5%" >

**5.1**

</td>
<td width="50%">
Use class names carefully to avoid conflicts with existing JavaScript events.
</td>

<td width="45%">

```dart
// File .html

// Bad
<!-- Existing button -->
<button class="btn-change-time" width="50px">
  Change delivery time
</button>

<!-- New button -->
<button class="btn-change-time" width="30px">
  Change order time
</button>

// Good 👍
<!-- Existing button -->
<button class="btn-change-time" width="50px">
  Change delivery time
</button>

<!-- New button -->
<button class="btn-change-order-time" width="30px">
  Change order time
</button>

// File .js

// Existing JS event
$('.btn-change-time').on('click', function() {
  openCalendarPopup();
})
```

</td>
</tr>
<tr id="5.2">
<td width="5%" >

**5.2**

</td>
<td width="50%">
Use unique IDs for event bindings to ensure distinct functionality and avoid conflicts.
</td>

<td width="45%">

```dart
// Example 1

// File .html

// Bad

<!-- Existing button -->
<button id="btn-submit-order" class="btn-submit">
  Submit order
</button>

<!-- New button -->
<button id="btn-cancel-order" class="btn-submit">
  Cancel order
</button>

<script>
// Existing JS event
$('.btn-submit').on('click', function() {
  formValidate();
})
</script>

// Good 👍
<!-- Existing button -->
<button id="btn-submit-order" class="btn-submit">
  Submit order
</button>

<!-- New button -->
<button id="btn-cancel-order" class="btn-submit">
  Cancel order
</button>

<script>
// Existing JS event
$('#btn-submit-order').on('click', function() {
  formValidate();
})
</script>

// Example 2

// Bad
<input type="text" id="customer-name" value="Jane"><br>
<input type="text" id="customer-name" value="David"><br>

<script>
  console.log($('#customer-name').val());
  // => Result: Jane
</script>
```

</td>
</tr>
</table>
<br>

## 6. Handle default when the get value does not exist in the database

<table>
<tr id="6.1">
<td width="5%" >

**6.1**

</td>
<td width="50%">
Have to handle default when the get value does not exist in the database.<br>
※ If you're unsure how to handle the default case, you need to consult QA.
</td>

<td width="45%">

Table: `categories`

| id | name | sort_number |
| - | - | - |
| 1 | Category 1 | 1 |
| 2 | Category 2 | 2 |

Requirements:<br>
Add new record to `categories` table with:<br>
`id` = auto increment<br>
`name` = "Category 3"<br>
**`sort_number` = (Get max `sort_number` in `categories` table) + 1**<br>

Sample code:

```php
$queryResult = DB::table('categories')->query()
    ->select('sort_number')
    ->orderBy('sort_number', 'desc')
    ->first();
```

In case there are no records in the `categories` table, the above query will return NULL.<br>
Therefore, we need to handle a default value for that scenario.

```php
// Bad
// Without handle default value
$maxSortNumber = $queryResult->sort_number;

// Good 👍
// With handle default value
$maxSortNumber = $queryResult->sort_number ?? 0;

$newCategory = new Category();
$newCategory->name = 'Category 3';
$newCategory->sort_number = $maxSortNumber + 1;
$newCategory->save();
```

</td>
</tr>
</table>
<br>

## 7. Duplicate Vue instances after upgrading Nuxt

<table>
<tr id="7.1">
<td width="5%" >

**7.1**

</td>
<td width="50%">
When upgrading Nuxt, the Vue version bundled internally by Nuxt is upgraded as well. If Vue was also installed manually as a direct dependency of the project, that manual copy keeps its old, pinned version. As a result, two different Vue instances run at the same time in the app.<br><br>
Symptoms: "Vue detected multiple instances" warning, broken reactivity, `provide`/`inject` not working across component boundaries, components not updating as expected.<br><br>
Fix: pin a single Vue version across the whole dependency tree at install time, and add a Vite dedupe as a safety net at build time in case any duplicate copy still slips through (e.g. via workspace/monorepo linking).
</td>

<td width="45%">

```dart
// package.json
// Pick the block that matches your package manager,
// pin the version to the same Vue version Nuxt uses.

// npm
{
  "overrides": {
    "vue": "<version-of-vue-used-by-nuxt>"
  }
}

// yarn
{
  "resolutions": {
    "vue": "<version-of-vue-used-by-nuxt>"
  }
}

// pnpm
{
  "pnpm": {
    "overrides": {
      "vue": "<version-of-vue-used-by-nuxt>"
    }
  }
}
```

```dart
// nuxt.config.ts
// Safety net: force Vite to collapse any remaining
// duplicate 'vue' imports to a single module instance.
export default defineNuxtConfig({
  vite: {
    resolve: {
      dedupe: ['vue'],
    },
  },
});
```

After changing the config, delete `node_modules` and the lockfile, reinstall, then verify only one version remains:
```dart
npm ls vue
```

</td>
</tr>
</table>
<br>

## 8. Confirm the data loading strategy for screens with large data

<table>
<tr id="8.1">
<td width="5%" >

**8.1**

</td>
<td width="50%">

Confirm the data loading strategy with the customer **at the start of the project**, before implementing list/search screens.<br>
Loading all data will certainly cause a performance problem in the future, so two things must be clarified in the design phase:<br>
1. Can pagination be applied, or is loading all data mandatory?<br>
2. If loading all data is mandatory: will the data volume grow large enough to cause a performance problem?<br>

※ If the answer is unclear, consult QA / BrSE and confirm with the Japanese side before implementing.

</td>
<td width="45%">

Confirmation checklist:

| Item | To confirm |
| - | - |
| Design | Does the screen design allow pagination, or must all data be shown at once? |
| Data volume | Expected maximum number of records (at release / after a few years)? |
| Growth | How many records are added per month/year? |
| Scope | Which screens are affected? |

Confirming after implementation is too late: the countermeasures below change screen behavior, so a late change means rework and degrade risk.

</td>
</tr>
<tr id="8.2">
<td width="5%" >

**8.2**

</td>
<td width="50%">

Countermeasures when all data must be loaded.<br>
Infinite scroll and virtual scroll solve two different bottlenecks, so they can be applied separately or combined.

</td>
<td width="45%">

| Technique | Reduces load on | How it works |
| - | - | - |
| Infinite scroll | Back-end / network | Fetch a fixed number of records per request (like pagination). When the user scrolls near the end of the currently loaded data, load the next chunk |
| Virtual scroll | Front-end / browser | Render only the rows visible in the viewport instead of rendering the whole table. Rendering all rows normally makes the browser lag when the row count is large |

If the screen already uses a table/grid library, check whether that library supports virtual scroll before implementing it manually.<br>
For manual handling, `@tanstack/vue-virtual` can be used as a reference (many other libraries are available - choose depending on the project).

```dart
// Virtual scroll (reference: @tanstack/vue-virtual)
const rowVirtualizer = useVirtualizer({
  count: rows.length,     // total rows loaded in memory
  getScrollElement: () => scrollEl.value,
  estimateSize: () => 40, // row height (px)
  overscan: 10,
});
```

</td>
</tr>
<tr id="8.3">
<td width="5%" >

**8.3**

</td>
<td width="50%">
High-risk screens when applying infinite scroll

</td>
<td width="45%">

| Screen type | Risk |
| - | - |
| Inline input + save the whole list | Rows that are not loaded yet do not exist in the DOM, so their values are not posted to the server → data loss on save |
| Select box / "select all" checkbox | The meaning of "all" becomes ambiguous: only the loaded rows, or all rows matching the search condition? |

</td>
</tr>
</table>
<br>

## 9. Manage transaction ownership and rollback

Building the response failed after the transaction had committed. The `catch` block then tried to roll back the finished transaction, and the log showed only the rollback error, hiding the original failure.

<table>
<tr id="9.1">
<td width="5%">

**9.1**

</td>
<td width="50%">

**The caller that opens a transaction owns its commit and rollback.** A helper that receives the transaction performs its work and lets errors propagate. This lets the caller roll back all changes if a later step fails.

</td>
<td width="45%">

```javascript
// Bad
async function saveItem(item, tx) {
  await tx.insert(item);
  await tx.commit(); // The caller may still have work to do.
}

// Good
async function saveItem(item, tx) {
  await tx.insert(item);
}
```

</td>
</tr>
<tr id="9.2">
<td width="5%">

**9.2**

</td>
<td width="50%">

**Commit before post-processing.** Keep only the reads and writes that must succeed together inside the `try` block whose `catch` rolls back the transaction. After commit, build the response outside that `try` block, including any reads used only to format the response.

</td>
<td width="45%">

```javascript
// Bad
const tx = await db.begin();
try {
  await saveItem(item, tx);
  await tx.commit();
  return await buildResponse(item);
} catch (error) {
  await tx.rollback(); // Also runs if buildResponse fails.
  throw error;
}

// Good
const tx = await db.begin();
try {
  await saveItem(item, tx);
} catch (error) {
  await tx.rollback();
  throw error;
}
await tx.commit();
return buildResponse(item);
```

</td>
</tr>
</table>
