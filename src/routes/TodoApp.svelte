<script>
  import {onMount} from 'svelte';

    let todoItem = $state('');
    let todoList = $state([]);
    let storedList;

    onMount(() => {
        storedList = localStorage.getItem('storedList');
        if (storedList) {
        todoList = JSON.parse(storedList);
        }
    })

    function saveList() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    function addItem(event){
        //prevent form from destroying page
        event.preventDefault();

        if (!todoItem.trim()) {
        return;
        }

        //adding todoItem to todoList
        todoList = [...todoList, {
            text: todoItem,
            done: false
        }];

        //clearing value of todoItem
        todoItem = '';
        saveList();
    }
    //$inspect(todoList);
    function removeItem(index){
        todoList.splice(index,1);
        saveList();
    }

</script>


<div class="todo-card">

<header>
    <div class="title-container">
        <div class="title-text">
            <p class="eyebrow">✦ NO MORE HORSIN' AROUND ✦</p>
            <h1>Get Er Done!</h1>
            <p class="subtitle">Get off yer arse and saddle up</p>
        </div>
        <img src="/horse.png" alt="Horse" class="horse" />
    </div>
</header>

<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem} placeholder="Add to yer list here"/>
    <button type="submit" class="add-button">+ Add to the list</button>
</form>

<section class="todo-list">
    <h2>To-Dos:</h2>

    {#if todoList.length === 0}
    <p class="empty">There are no To-Dos for Today.</p>
    {:else}
    <ul>
        {#each todoList as item, index}
        <li>
            <label class="task">
            <input type="checkbox" bind:checked={item.done} onchange={saveList}/>
            <span class:done={item.done}>{item.text}</span>
            </label>

            <button type="button" class="remove-button" onclick={() => removeItem(index)} aria-label="Remove task" title="Remove task">✕</button>
        </li>
        {/each}
    </ul>
    {/if}
</section>

</div>