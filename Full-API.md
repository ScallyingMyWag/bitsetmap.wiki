## Caution! None of the API is safe against fuzzed random integer inputs.
Contract is: Keys came from the container. Under that contract, ```try_X()``` is safe.

## Beginner API
| API | Suggestion |
| --- | --- |
| Constructor | Use any |
| Insertion | Use: ```emplace()``` or ```insert()``` |
| Erase | Use: ```erase(iterator)``` or ```try_erase(handle)``` |
| Access | Use: ```try_at(handle)``` or ```*iterator``` |
| Helpers | Use: ```is_alive(handle)```, ```size()```, ```is_empty()```, ```reserve(elements)``` |
| AVOID | ```at()```, ```density()```, ```compress()```, ```shrink_to_fit()```, ```clear()```, Branched iterators |

## API
| Template Parameters | Description |
| --- | --- |
| ```class T``` | Type to store |
| ```uint32_t t_VM_reserve_elements``` | Max elements which will ever be stored |
| ```use_generations_concept t_use_generations``` | Concept enables generations. Default is no_generations. Use: ```no_generations``` or ```use_generations``` |

| handle | Description |
| --- | --- |
| ```index``` | Offset into storage |
| ```generation``` | Generation of slot upon insertion, exists if using ```use_generations``` |

| Constructors | Description |
| --- | --- |
| ```bitset_map()``` | Allocates one page |
| ```bitset_map(uint32_t p_element_count, const T& p_value)``` | Fills with ```p_element_count``` count of ```p_value``` |
| ```bitset_map(t_range&& p_range)``` | Constructs using range |
| ```bitset_map(t_iterator p_first, t_iterator p_last)``` | Constructs using iterators |
| ```bitset_map(const bitset_map& p_other)``` | Deep copy, maintaining layout |
| ```bitset_map(bitset_map&& p_other)``` | Steals and resets other's members |
| ```~bitset_map()``` | Deallocates, nothrow |

- All insert invalidate iterators. Pointers and handles remain valid.
- Time complexity: O(1) except on page commit

| Insert | Description |
| --- | --- |
| ```handle emplace(Args&&... p_args)``` | Inserts element, forwards args, biases free list, returns handle |
| ```handle insert(const T& p_value)``` | Inserts by copy construction |
| ```handle insert(T&& p_value)``` | Inserts by move construction |
| ```handle emplace_back(Args&&... p_args)``` | Inserts element, forwards args, ignores free list and pushes to the end, returns handle |
| ```handle push_back(const T& p_value)``` | Back inserts by copy construction |
| ```handle push_back(T&& p_value)``` | Back inserts by move construction |
| ```handle emplace_back_unchecked(Args&&... p_args)``` | Inserts element, forwards args, ignores free list and pushes to the end, assuming avaliable space, otherwise UB, returns handle |
| ```handle push_back_unchecked(const T& p_value)``` | Back inserts by copy construction |
| ```handle push_back_unchecked(T&& p_value)``` | Back inserts by move construction |

- All erase invalidates iterators, pointers and handles remain valid.
- All erase is not bounds checked, assumes key is from container.
- All erase make handles stale in generational mode.
- ```is_generation()``` acts as liveness and freshness check for ```try_erase()```. For any key passed out by the container, ```is_generation() == true``` implies liveness.
- No iterator ```try_erase()```. Iterator passed implied to be pointing to live element.
- Time complexity: O(1)

| Erase | Description |
| --- | --- |
| ```void erase(uint32_t p_index)``` | Erases element by index |
| ```void erase(handle p_handle)``` | Erases element by handle |
| ```void erase(T* p_element)``` | Erases element by pointer to element |
| ```t_iterator erase(const t_iterator& p_iterator)``` | Erases element by iterator, invalidating that iterator, and returning a valid iterator to the next element |
| ```void try_erase(uint32_t p_index, uint32_t p_generation)``` | Erases element by index, if valid |
| ```void try_erase(uint32_t p_index)``` | Erases element by index, if valid |
| ```void try_erase(handle p_handle)``` | Erases element by handle, if valid |
| ```void try_erase(T* p_element, uint32_t p_generation)``` | Erases element by pointer to element, if valid |
| ```try_erase(T* p_element)``` | Erases element by pointer to element, if valid |

- at is direct pointer + offset access.
- All at is not bounds checked, assumes key is from container.
- No ```at(ptr)```. Use ```*ptr```.
- No ```at(iterator)```. Use ```*iterator```.
- Time complexity: O(1)

| Access | Description |
| --- | --- |
| ```[[nodiscard]] T& at(uint32_t p_index)``` | Access by index |
| ```[[nodiscard]] T& at(handle p_handle)``` | Access by handle |
| ```[[nodiscard]] T* try_at(uint32_t p_index, uint32_t p_generation)``` | Access by index, returns ```nullptr``` if invalid |
| ```[[nodiscard]] T* try_at(uint32_t p_index)``` | Access by index, returns ```nullptr``` if invalid |
| ```[[nodiscard]] T* try_at(handle p_handle)``` | Access by handle, returns ```nullptr``` if invalid |
| ```[[nodiscard]] T* try_at(T* p_element, uint32_t p_generation)``` | Access by pointer to element, returns ```nullptr``` if invalid |
| ```[[nodiscard]] T* try_at(T* p_element)``` | Access by pointer to element, returns ```nullptr``` if invalid |

- is alive is direct pointer + offset bit lookup.
- is alive used in non generational ```try_X()``` functions.
- All is alive is not bounds checked, assumes key is from container.
- No ```is_alive(iterator)```. ```iterator != end()``` implies liveness.
- Time complexity: O(1)

| Is Alive | Description |
| --- | --- |
| ```[[nodiscard]] bool is_alive(uint32_t p_index)``` | Check liveness by index |
| ```[[nodiscard]] bool is_alive(handle p_handle)``` | Check liveness by handle |
| ```[[nodiscard]] bool is_alive(T* p_element)``` | Check liveness by pointer to element |

- is generation is direct pointer + offset generation lookup and comparison.
- is generation used in generational mode ```try_X()``` functions.
- All is generation is not bounds checked, assumes key is from container.
- No ```is_generation(iterator)```. ```iterator != end()``` implies valid generation.
- Time complexity: O(1)

| Is Generation | Description |
| --- | --- |
| ```[[nodiscard]] bool is_generation(uint32_t p_index, uint32_t p_generation)``` | Check generation by index |
| ```[[nodiscard]] bool is_generation(handle p_handle)``` | Check generation by handle |
| ```[[nodiscard]] bool is_generation(T* p_element, uint32_t p_generation)``` | Check generation by pointer to element |

- Can return modifiable generation. Use as you will.
- get generation is direct pointer + offset generation lookup.
- All is generation is not bounds checked, assumes key is from container.
- Time complexity: O(1)

| Get Generation | Description |
| --- | --- |
| ```[[nodiscard]] uint32_t& get_generation(uint32_t p_index)``` | Get generation by index |
| ```[[nodiscard]] uint32_t& get_generation(handle p_handle)``` | Get generation by handle |
| ```[[nodiscard]] uint32_t& get_generation(T* p_element)``` | Get generation by pointer to element |
| ```[[nodiscard]] uint32_t& get_generation(const iterator& p_iterator)``` | Get generation by iterator |

| Helpers | Description |
| --- | --- |
| ```[[nodiscard]] bool is_empty()``` | ```true``` if empty. O(1) |
| ```[[nodiscard]] uint32_t size()``` | Get count of elements. O(1) |
| ```[[nodiscard]] uint32_t back_capacity()``` | Get count of slots you could back insert into without growth. O(1) |
| ```[[nodiscard]] float density()``` | Get percentage of filled slots. UB on fresh, never inserted into container. O(1) |
| ```[[nodiscard]] float try_density()``` | Get percentage of filled slots. Divide by zero checked. O(1) |
| ```void reserve(uint32_t p_reserve_count)``` | Commit virtual memory for ```p_reserve_count``` total elements. Not O(1) |
| ```template<return_remap_map_concept t_return_map, class Allocator> remap_map compress()``` | Compacts elements to the front of the container. Breaks pointer stability. Releases pages of memory past last compressed element. ```is_alive()``` and ```is_generation()``` can no longer be trusted for stale handles/heys, they are only valid for valid handles/keys, so call only if there is no stale or invalid handles/keys. ```return_remap_map_concept``` controls returning remap map. Default is ```remap_map```. Use: ```remap_map``` or ```no_map```. ```Allocator``` controls allocator for ```scw::remap_map```. Defailt is ```std::allocator<uint32_t>```. Not O(1) |
| ```void shrink_to_fit()``` | Releases pages of memory past last element. Maintains pointer stability. Like ```compress()```, ```is_alive()``` and ```is_generation()``` can no longer be trusted for stale handles/keys, they are only valid for valid handles/keys, so call only if there is no stale or invalid handles/keys. Not O(1) |
| ```void clear()``` | Resets container to empty state, without releasing committed memory. Leaves slot generation counts unchanged. Not O(1) |

- Iteration functions may advance to first live element on call.

| Iterators | Description |
| --- | --- |
| ```[[nodiscard]] iterator begin()``` | Returns iterator to first element using bitscan iteration. Not O(1) |
| ```[[nodiscard]] iterator end()``` | Returns iterator one past the conatiner end. ```operator++``` and ```operator--``` are invalid. O(1) |
| ```[[nodiscard]] iterator last()``` | Returns iterator one past the last element using bitscan iteration. O(1) |
| ```[[nodiscard]] const_iterator cbegin()``` | Returns const iterator to first element using bitscan iteration. Not O(1) |
| ```[[nodiscard]] const_iterator cend()``` | Returns const iterator one past the conatiner end. ```operator++``` and ```operator--``` are invalid. O(1) |
| ```[[nodiscard]] const_iterator clast()``` | Returns const iterator one past the last element using bitscan iteration. O(1) |
| ```[[nodiscard]] branched_iterator begin_branched()``` | Returns iterator to first element using branched iteration. Not O(1) |
| ```[[nodiscard]] branched_iterator end_branched()``` | Returns iterator one past the conatiner end. ```operator++``` and ```operator--``` are invalid. O(1) |
| ```[[nodiscard]] branched_iterator last_branched()``` | Returns iterator one past the last element using branched iteration. O(1) |
| ```[[nodiscard]] const_branched_iterator cbegin_branched()``` | Returns const iterator to first element using branched iteration. Not O(1) |
| ```[[nodiscard]] const_branched_iterator cend_branched()``` | Returns const iterator one past the conatiner end. ```operator++``` and ```operator--``` are invalid. O(1) |
| ```[[nodiscard]] const_branched_iterator clast_branched()``` | Returns const iterator one past the last element using branched iteration. O(1) |

- remap map is not user constructable.

| Remap Map | Description |
| --- | --- |
| ```[[nodiscard]] uint32_t find(uint32_t p_key)``` | Finds new index of ```p_key``` after ```compress()```. Failure to find key returns ```p_key``` to avoid branch in user code. Technically O(1), but may scan |
| ```[[nodiscard]] bool is_empty()``` | ```true``` if empty. O(1) |