#### Contents:  

- [Binary Search](https://github.com/Bubblemelon/algorithms/wiki/Search-Algorithms#binary-search)   
- [Linear Search](https://github.com/Bubblemelon/algorithms/wiki/Search-Algorithms#linear-search)

### [Binary Search](https://github.com/Bubblemelon/algorithms/wiki/Search-Algorithms#binary-search)

<table style="width:100%">
  <tr>
    <td colspan="2" align="center">
      <code><a href="https://github.com/Bubblemelon/algorithms/blob/master/Search%20Algorithms/BinarySearch.cs">BinarySearch</a></code> Class
    </td>
  </tr>
  <tr>
    <td rowspan="2" nowrap>
      <code>public int binarysearch( int[] array, int query )</code>
    </td>
    <td align="left">
      Takes an array (search source) and an integer (query subject, also known as the search term).
      <br/>
      Returns the element's index i.e. the position where the query was found.
      <br/>
      <br/>
      This parameter array must be <b>Sorted</b>.
    </td>
  </tr>
  <tr>
    <td>
      <b>The Recipe:</b>
      <br/>
      <br/>
      This algorithm begins searching at the mid point of the array, and compares the element at this mid point with the search term.
      <br/>
      <br/>
      If the search term <b>is less</b> than the middle element in the list:
      <br/>
      The second half (latter half) of the list is discarded for the next search and the other half is used for the next search.
      <br/>
      <br/>
      If the query <b>is larger</b> than middle element), discard the first half (former half) for the next search and use the second half to search.
      <br/>
      <br/>
      This iteration of comparing with the middle element of (subsections of the array) & dividing ends when, the query is found or until the query wasn't found (as in there are no more elements in the array to compare with).
      <br/>
      <br/>
      <a href="https://www.youtube.com/watch?v=aK-gfRD2HQw">Binary Search Video</a>
    </td>
  </tr>
</table>

### [Linear Search](https://github.com/Bubblemelon/algorithms/wiki/Search-Algorithms#linear-search)

<table style="width:100%">
  <tr>
    <td colspan="2" align="center">
      <code><a href="https://github.com/Bubblemelon/algorithms/blob/master/Search%20Algorithms/LinearSearch.cs">LinearSearch</a></code> Class
    </td>
  </tr>
  <tr>
    <td rowspan="2" nowrap>
      <code>public int linearsearch( int[] array, int query )</code>
    </td>
    <td align="left">
      Takes an array (the search source) and an integer (query subject).
      <br/>
      Returns the element's index i.e. the position where the query was found.
      <br/>
      <br/>
      This array can be <b>Unsorted</b>.  
    </td>
  </tr>
  <tr>
    <td>
      <b>The Recipe:</b>
      <br/>
      <br/>
       This algorithm seqentially searches the array beginning from index <code>0</code>,
       up till the integer is found and returns the index at the position where this integer matches the search query.
       <br/>
       <br/>
       Otherwise it will iterate until the end of the Array and return <code>-1</code>, indicating that is was not found.
       <br/>
       <br/>
       <a href="https://www.youtube.com/watch?v=0IsT4kA2AnM">Linear Search Video</a>  
    </td>
  </tr>
</table> 