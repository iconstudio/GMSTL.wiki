In edit

## Attribute
function check_all(begin, end, predicate)

function check_any(begin, end, predicate)

function check_none(begin, end, predicate)

## Iterate
function foreach(begin, end, predicate)

function copy(begin, end, output)

function copy_n(begin, number, output)

function copy_if(begin, end, output, predicate)

function accumulate(begin, end, init, predicate)

function find(begin, end, value, [comparator=compare_equal])

function find_if(begin, end, predicate)

function count(begin, end, value)

function count_if(begin, end, predicate)

## Modify
function swap(iterator_1, iterator_2)

function swap_range(begin, end, output)

function erase(begin, end)

function replace(begin, end, old_value, new_value)

function replace_if(begin, end, predicate, new_value)

function replace_copy(begin, end, output, old_value, new_value)

function remove(begin, end, value)

function remove_if(begin, end, predicate)

function move(begin, end, output)

function fill(begin, end, value)

function rotate(begin, middle, end)

function reverse(begin, end)

function transform(begin, end, output, unary_predicate)

function transform_binary(begin, end, another_begin, output, binary_predicate)

## Search
function min_element(begin, end, [comparator=compare_less])

function max_element(begin, end, [comparator=compare_less])

function lower_bound(begin, end, value, [comparator=compare_less])
// return the first and largest element which less than value.

function upper_bound(begin, end, value, [comparator=compare_less])
// return a greater element to the value.

function binary_search(begin, end, value, [comparator=compare_less])

## Divide and Conquer
function unguarded_partition(begin, end, pivot, [comparator=compare_less])

function partition(begin, end, predicate)

function sort_median(begin, middle, end, [comparator])
///sort median of three elements to middle

function predict_median(begin, middle, end, [comparator])
// sort median element to middle

function partition_by_median_guess(begin, end, [comparator=compare_less])
// partition_by_median_guess[First, Last), using Comparator

function is_partitioned(begin, end, predicate)

## Sort
function sort(begin, end, [comparator])
// quick sort

function stable_sort(begin, end, [comparator=compare_less])
// selection sort

function insertion_sort(begin, end, [comparator=compare_less])

function merge(begin, end, other_begin, other_end, output, [comparator=compare_less])

function inplace_merge(begin, middle, end, [comparator=compare_less])

function merge_sort(begin, end, [comparator=compare_less])

function nth_element(begin, nth, end, [comparator=compare_less])

function is_sorted(begin, end, [comparator=compare_less])

## Others
function shuffle(begin, end, [engine=irandom_range])

function random_shuffle(begin, end, [generator=irandom])
