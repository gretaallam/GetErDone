<script>
  import { updated } from "$app/state";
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

<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem}/>
    <button type="submit">Add Item</button>
</form>

<div class="doto-list">
    <ul>
        {#each todoList as item, index}
            <li>
                <input type="checkbox" bind:checked={item.done} onchange={saveList}>
                <span class:done={item.done}>{item.text}</span>
                <button type="button" onclick={() => removeItem(index)}>Did That Done That</button>
            </li>
        {/each}
    </ul>
</div>

<style>
    ul {
        list-style: none;
        margin: 0;
        padding: 0;
    }
    .done {
        color: rgb(225, 85, 111);
        text-decoration: line-through;
    }
</style>