
### - Closure example:
```swift
func fetchData(completion: (Result<T, E>) -> void)
```

If many would callback hell:
```swift
fetchData { data1 in
	fetchData { data2 in 
		fetchData { data3 in 
		}
	}	   
}
```

### - Return example:
```swift
func fetchData() async -> Result<T, E>
```

If many:
```swift
let data1 = await fetchData() 
let data2 = await fetchData() 
let data3 = await fetchData() 
```
