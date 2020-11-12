///@function erase(begin, end)
function erase(First, Last)

///@function check_all(begin, end, predicate)
function check_all(First, Last, Pred)

///@function check_any(begin, end, predicate)
function check_any(First, Last, Pred)

///@function check_none(begin, end, predicate)
function check_none(First, Last, Pred)

///@function foreach(begin, end, predicate)
function foreach(First, Last, Pred)
In edit

///@function find(begin, end, value, [comparator=compare_equal])
function find(First, Last, Value)

///@function find_if(begin, end, predicate)
function find_if(First, Last, Pred)

///@function count(begin, end, value)
function count(First, Last, Value)

///@function count_if(begin, end, predicate)
function count_if(First, Last, Pred)

///@function accumulate(begin, end, init, predicate)
function accumulate(First, Last, Init)

///@function swap(iterator_1, iterator_2)
function swap(ItA, ItB)

///@function swap_range(begin, end, output)
function swap_range(First, Last, Output)

///@function copy(begin, end, output)
function copy(First, Last, Output)

///@function copy_n(begin, number, output)
function copy_n(First, Number, Output)

///@function copy_if(begin, end, output, predicate)
function copy_if(First, Last, Output, Pred)

///@function replace(begin, end, old_value, new_value)
function replace(First, Last, OldVal, NewVal)

///@function replace_if(begin, end, predicate, new_value)
function replace_if(First, Last, Pred, NewVal)

///@function replace_copy(begin, end, output, old_value, new_value)
function replace_copy(First, Last, Output, OldVal, NewVal)

///@function remove(begin, end, value)
function remove(First, Last, Value)

///@function remove_if(begin, end, predicate)
function remove_if(First, Last, Pred)

///@function move(begin, end, output)
function move(First, Last, Output)

///@function fill(begin, end, value)
function fill(First, Last, Value)

///@function rotate(begin, middle, end)
function rotate(First, Middle, Last)

///@function reverse(begin, end)
function reverse(First, Last)

///@function transform(begin, end, output, unary_predicate)
function transform(First, Last, Output, Pred)

///@function transform_binary(begin, end, another_begin, output, binary_predicate)
function transform_binary(First, Last, PairFirst, Output, Pred)

///@function min_element(begin, end, [comparator=compare_less])
function min_element(First, Last)

///@function max_element(begin, end, [comparator=compare_less])
function max_element(First, Last)

///@function lower_bound(begin, end, value, [comparator=compare_less])
function lower_bound(First, Last, Value) // return the first and largest element which less than value.

///@function upper_bound(begin, end, value, [comparator=compare_less])
function upper_bound(First, Last, Value) // return a greater element to the value.

///@function binary_search(begin, end, value, [comparator=compare_less])
function binary_search(First, Last, Value)

///@function sort(begin, end, [comparator])
///@description quick sort
function sort(First, Last)

///@function stable_sort(begin, end, [comparator=compare_less])
///@description selection sort
function stable_sort(First, Last)

///@function insertion_sort(begin, end, [comparator=compare_less])
function insertion_sort(First, Last)

///@function merge_sort(begin, end, [comparator=compare_less])
function merge_sort(First, Last)

///@function IMPLEMENTED FROM VS
///@description sort median of three elements to middle
function sort_median(First, Middle, Last, Comparator)

///@function IMPLEMENTED FROM VS
///@description sort median element to middle
function predict_median(First, Middle, Last, Comparator)

///@function IMPLEMENTED FROM VS
///@description partition [First, Last), using Comparator
function partition_by_median_guess(First, Last, Comparator)

///@function nth_element(begin, nth, end, [comparator=compare_less])
function nth_element(First, Nth, Last)

///@function is_sorted(begin, end, [comparator=compare_less])
function is_sorted(First, Last)

///@function unguarded_partition(begin, end, pivot, [comparator=compare_less])
function unguarded_partition(First, Last, Pivot)

///@function partition(begin, end, predicate)
function partition(First, Last, Pred)

///@function is_partitioned(begin, end, predicate)
function is_partitioned(First, Last, Pred)

///@function merge(begin, end, other_begin, other_end, output, [comparator=compare_less])
function merge(First, Last, OtherFirst, OtherLast, Output)

///@function inplace_merge(begin, middle, end, [comparator=compare_less])
function inplace_merge(First, Middle, Last)

///@function shuffle(begin, end, [engine=irandom_range])
function shuffle(First, Last)

///@function random_shuffle(begin, end, [generator=irandom])
function random_shuffle(First, Last)
