Welcome to the ws2ten1-chunkrequests wiki!

```puml
@startuml

package "Application" {
  [Controller/Usecase]
}

package "Domain" {
  [Chunk]
  [Service]
}

package "Infrastructure" {
  [Repository]
  [ChunkRequest]
  [spring-data-mirage]
}


[Controller/Usecase] -d-> [ChunkRequest]: request body
[Controller/Usecase] -d-> [Chunk]: response body
[Controller/Usecase] -d-> [Service]

[Service] -d-> [Chunk]: ChunkFactory
[Service] -d-> [Repository]: use
[Chunk] -d-> [ChunkRequest]: next/prev Chunkable
[Repository] -d-> [ChunkRequest]: condition
[Repository] -d-> [ChunkRequest]: PaginationTokenEncoder
[spring-data-mirage] -u-> [ChunkRequest]: condition

@enduml
```