Creem un array de int cu 10 elemente:
```go
array := [10]int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
```

Creem un slice de int cu 3 elemente din array-ul de mai sus:
```go
slice1 := array[0:3]
```
Haideti sa vedem cum arata slice-ul si array-ul:
```go
fmt.Printf("Array: %#v", array)
fmt.Printf("Slice: %#v", slice1)
// output-ul:
// Array: [10]int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
// Slice: []int{1, 2, 3}
```

acum haideti sa fortam norocul si sa obtinem un index care nu exista in slice, de exemplu 5:
```go
fmt.Printf("Slice[4]: %#v", slice[5])
// output-ul:
// panic: runtime error: index out of range [5] with length 3
```
Cu alte cuvinte slice-ul nu contine index-ul 5, si de aceea am primit eroarea de mai sus. Pare logic <br/>

Acum, haideti acum sa creem un nou slice, care sa contina elementele de la index 1 la indexul  care stim ci siguranta ca nu exista in slice, deci acel index 5. Ghiciti ce se va intampla?  <br/>
Haideti sa vedem:
```go
slice2 := slice[1:6]
fmt.Printf("Slice2: %#v", slice2)
// output-ul:
// Slice2: []int{2, 3, 4, 5, 6}
```
Ce s-a intamplat? <br/>
Surpriza : 
___slice2___ contine elementul de la index 1 din ___slice1___, si elementele de la index 2, 3, 4, 5 din ___array___ (care nu exista in insa slice-ul initial.) <br/>

Daca nu ma credeti, haideti sa vedem ce se intampla daca modificam elementul de la index 2 din ___slice2___:

```go
slice2[2] = 100 //anterior valoarea era 4
fmt.Printf("Slice2: %#v", slice2)
fmt.Printf("Array: %#v", array)
// output-ul:
// Slice2: []int{2, 3, 100, 5, 6}
// Array: [10]int{1, 2, 100, 4, 5, 6, 7, 8, 9, 10}
```
___slice2___ contine elementul de la index 2 din ___array___, si nu din ___slice1___, asa cum probabil v-ati fi asteptat. <br/>

De tinut minte: <br/>
Cand creem un slice din alt slice sau array, dincolo de numarul de elemente pe care indicam ca le vrem in noul slice obtinem capatul de sus al noului slice din array-ul initial. <br/> 
In cazul de fata, __slice1__ contine 3 elemente dar are capacitatea de 10 elemente a array-ului initial. <br/>
Asa se explica de ce am putut crea un ___slice2___ cu 5 elemente, desi ___slice1___ contine doar 3 elemente. <br/>
```go
fmt.Printf("Slice1 len: %d", len(slice1), cap(slice1))
// output-ul:
// Slice1 len: 3, cap: 10
```
se vede clar  capacitatea ___slice1___ este de 10 elemente. <br/>

Acest efect l-am folosit pentru a crea un pachet care verifica daca doua slice-uri au acelasi underlaying array. https://github.com/doITmagic/go-snippets/tree/main/slices <br/> 

