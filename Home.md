There are essentially three features in uperm.  

1. Counting the number of unique pairs of N elements:  
     uperm::num_unique_pairs(N);  
     uperm::num_unique_pairs_lt_max(N,MAX); //number of pairs with LHS index less than some value. 
     uperm::num_unique_pairs_ge_min(N,MIN); //number of pairs with LHS index greater or equal some min value.  

   Additionally, counting the number of unique permutations of N elements that arrises from swapping L pairs of elements:
     uperm::num_unique_permutations(N,L);

2. Generating a list of these permutations of N elements via L pairwise swaps via
    uperm::get_all_unique_permutations<N,L>();

3. Evaluation of a particular list of swaps (index_permutation_list) via:  
    uperm::execute_permutation<input_class_type,L>(index_permutation_list&, input_container&);
