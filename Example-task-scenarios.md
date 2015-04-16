Some example scenarios that should be able to be expressed as tasks and executed as expected.

Very incomplete. More edge cases should be added.

## Depending on Success of Previous Tasks
1. mine a block
2. if mining was successful, craft an item;
   if not, go home now
3. if crafting was successful, go home

## Multiple Tasks, not interfering
1. start cooking some food
2. start cooking some other food
3. when both are done, go home

## Multiple Tasks, interfering
1. add a task for mining diamond
2. add a task for mining gold
3. bot arrives at an area with gold and diamond
4. bot should start with one of them and not mine both at the same time