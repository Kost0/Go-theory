### Список сущностей

- [Mutex](#mutex) (mutual exclusion)
- [RWMutex](#rwmutex)
- [WaitGroup](#waitgroup)
- [Cond](#cond)
- [Once](#once)
- [Map](#map)
- [Pool](#pool)
- [noCopy](#nocopy)


### Mutex
#### Структура:

``` go
type Mutex struct {
	state int32
	sema uint32
} 
```

\*sema - уникальный номер очереди ожидания, который используется функциями runtime

#### Методы:

<span style="color: #666666; font-size: 0.9em;">Псевдокод</span>

```
func Lock() {
	// fast path
	CompareAndSwap
	// если не занят занимаем
	// иначе slowpath
	Spinlock
	// возвращаем горутину в очередь p
	Semacquire
	// отправляем на sema
}
```


```
func Unlock() {
	AddInt(-1)
	if разблокировали разблокированный {
		fatal
	} 
	if starvation {
		Semrelease
		// Пробуждаем следующую в очереди горутину
	}
}
```

#### Starvation mode

 **Активация:** 
    В случае если горутина ждет на sema более 1мс
 **Деактивация:** 
 1. Если горутина ждала на sema менее 1мс
 2. Если на sema закончились горутины



### RWMutex

#### Структура:

``` go
type RWMutex struct {
    w                    Mutex  // для писателей
    writerSem      uint32 // семафор для ожидающих писателей
    readerSem     uint32 // семафор для ожидающих читателей
    readerCount  atomic.Int32 // количество читателей
    readerWait     atomic.Int32 // количество читателей, которых ждет писатель
}
```

#### Методы:

const rwmutexMaxReaders = 1 << 30

```
func RLock() bool {
		if readerCount.Add(1) < 0 {
			// Писатель занял, ждем на sema
			Semacquire
		} 
}
```

```
func TryRLock() bool {
		if readerCount.Add(1)< 0 {
			// Писатель занял, выходим
			return false
		} 
}
```

```
func RUnlock() {
	if readerCount.Add(-1) < 0 {
		// Писатель пытается получить mutex
		slowpath
		if readerWait.Add(-1) == 0 {
			// все читатели закончили, пробуждаем писателя
			Semrealese
		}
	}
}
```

```
func Lock() {
	// Блокируем mutex
	w.Lock()
	// Уменьшаем счетчик на максимально возможное количество читателей, чтобы читатели видели отрицательный счетчик
	readerCount.Add(-rwmutexMaxReaders)
	if readerWait != 0 {
		// Если нужно подождать читателей блокируемся на sema
		Semacquire
	}
}
```

```
func TryLock() {
	// Блокируем mutex
	w.Lock()
	if readerCount.Add(-rwmutexMaxReaders) != 0 {
		// Есть читатели, выходим
		return
	}
}
```

```
func Unlock() {
	readerCount.Add(rwmutexMaxReaders)
	for range readerCount {
		// Пробуждаем ждущих читателей
		Semrealese
	}
}
```



### WaitGroup

#### Структура:

```go
type WaitGroup struct {
    noCopy noCopy        // WaitGroup нельзя копировать
    // Bits (high to low):
	//   bits[0:32]  counter
	//   bits[32]    flag: synctest bubble membership
	//   bits[33:64] wait count
    state  atomic.Uint64 // комбинирует счетчик и количество ожидающих
    sema   uint32
}
```

#### Методы:

```
func Add(delta int) {
	// Увеличиваем счетчик
	state.Add(delta)
	// Счетчик не может оказаться отрицательным
	if v < 0 {
		panic
	}
	// Если есть ждущие горутины, мы не можем добавлять воркеров
	if w != 0 && delta > 0  && v == delta{
		panic
	} 
	// Если счетчик равен 0, пробуждаем ожидающих
	if v == 0 {
		for range w {
			Semrealese
		}
	}
}
```

```
func Done() {
	Add(-1)
}
```

```
func Wait() {
	for {
		// Если счетчик равен 0, некого ждать
		if v == 0 {
			return 
		}	
		// Блокируемся на sema
		semacquire
	}
}
```

```
func Go(f func()) {
	Add(1)
	go func() {
		defer Done()
		f()
	}
}
```



### Cond

#### Структура:

```go
type Cond struct {
    noCopy  noCopy
    L Locker  // обычно Mutex
    notify  notifyList
    checker copyChecker
}
```

#### Методы:

```
func Wait() {
	L.Unlock()
	// функции рантайма
	L.Lock()
}
```

```
func Signal() {
	// рантаймом пробуждаем 1 горутину
}
```

```
func Broadcast() {
	// рантаймом пробуждаем все горутины
}
```


### Once

#### Структура:

```go
type Once struct {
    _    noCopy
    done atomic.Bool     // Bool на самом деле uint32 и noCopy
    m    Mutex
}
```

#### Методы:

```
func Do(f func()) {
	// Если не выполнено
	if !done.Load() {
		// Запускаем slowpath
		doSlow
	}
}
```

```
func doSlow(f func()) {
	// Блокируем mutex
	m.Lock()
	// Разблокируем его в конце
	defer m.Unlock()
	// Повторная проверка, так как пока мы стояли на mutex функцию могли уже выполнить
	if !done.Load() {
		// После выполнения функции загружаем true
		defer done.Store(true)
		f()
	}
}
```

**Важный комментарий:** 

// Note: Here is an incorrect implementation of Do:  
//  
//  if o.done.CompareAndSwap(0, 1) {  
//     f()  
//  }  
//  
// Do guarantees that when it returns, f has finished.  
// This implementation would not implement that guarantee:  
// given two simultaneous calls, the winner of the cas would  
// call f, and the second would return immediately, without  
// waiting for the first's call to f to complete.  
// This is why the slow path falls back to a mutex, and why  
// the o.done.Store must be delayed until after f returns.

Суть в том, что если мы сразу проставим 1, пока мы будем выполнять функцию, может прийти еще одна горутина, увидеть 1, хотя функция еще не выполнена. Таким образом нарушается гарантия выполнения функции. В оригинальной реализации эту ошибку решает mutex, горутина будет блокироваться на нем, если кто-то уже выполняет эту функцию


В файле **oncefunc.go** реализованы функции для возврата и обработка паник **OnceFunc**, **OnceValue** для возврата одного значения, **OnceValues** для возврата двух значений 



### Map

#### Структура:

Ниже разобрана реализация sync.Map в Go 1.23. В Go 1.24 реализация по умолчанию перешла на хеш-префиксное дерево (HashTrieMap).

```go
type Map struct {
    _      noCopy
    mu     Mutex
    read   atomic.Pointer[readOnly]
    dirty  map[any]*entry
    misses int
}

type readOnly struct {
    m       map[any]*entry
    amended bool // true если dirty содержит ключи, которых нет в read
}

type entry struct {
    p atomic.Pointer[any]
}
```
#### Методы:

Load
CompareAndSwap
Delete
Clear
Swap
CompareAndDelete
LoadAndDelete
LoadOrStore
Range
Store

Механизм перехода dirty в read

```go
m.misses++  
if m.misses < len(m.dirty) {  
    return  
}  
m.read.Store(&readOnly{m: m.dirty})  
m.dirty = nil  
m.misses = 0
```



### Pool

#### Структура:

```go
type Pool struct {
    noCopy    noCopy
    local     unsafe.Pointer // локальные для каждого P
    localSize uintptr
    victim    unsafe.Pointer // пулы с предыдущего GC цикла
    victimSize uintptr
    New func() any
}
```
#### Методы:

```
func Put() {
	// 1. Кладем в private
	// 2. в shared
}
```

```
func Get() {
	// 1. Проверяем private
	// 2. Идем в shared
	// 3. stealing
}
```



### noCopy

Имплементирует интерфейс Locker, поэтому линтер не допускает передачу структур содержащих noCopy не по указателю

```go
func (*noCopy) Lock() {}

func (*noCopy) Unlock() {}
```