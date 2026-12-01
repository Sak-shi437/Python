# Python

LETS REWIND

Core language

Data types and mutability (list, tuple, set, dict, str). Mutable vs immutable, and why it matters
Dict and set internals (hashing, O(1) lookup), plus the time complexity of common operations
Comprehensions (list, dict, set) and generator expressions
Functions: *args, **kwargs, default argument pitfalls (the mutable default bug), scope (LEGB), closures
Lambda, map, filter, zip, enumerate, sorted with key
Exception handling: try/except/else/finally, custom exceptions
Context managers (with, __enter__/__exit__)

Intermediate 

Iterators and generators (yield, lazy evaluation). Very relevant to streaming LLM responses and large datasets
Decorators (with and without arguments). Used for retry logic, logging and tool registration in agent frameworks
OOP: classes, inheritance, __init__, __str__/__repr__, dunder methods, @property, @classmethod vs @staticmethod, abstract classes
Shallow vs deep copy
is vs ==, and how Python memory management works (reference counting, garbage collection)


Tier 2: Very important for GenAI and agentic AI roles
Async programming: asyncio, async/await, event loop, gather, concurrency vs parallelism. This is crucial because agents make many parallel LLM and tool calls
Type hints and Pydantic: structured outputs, tool/function schemas, validation. Almost all modern LLM frameworks rely on this
Dataclasses and typing (Optional, Union, TypedDict, Literal, Protocol). LangGraph state is built on TypedDict
JSON handling and serialization: parsing LLM outputs, handling malformed JSON
Working with APIs: requests/httpx, REST, auth, retries with backoff, rate limiting, streaming responses
Multithreading vs multiprocessing vs asyncio, the GIL, and when to use which
Error handling and logging in production-style code
Environment and packaging: virtual environments, pip, requirements.txt/pyproject.toml, env variables and secrets
File and data handling: reading PDFs, CSVs and text, chunking logic, regex (re module). Useful for RAG preprocessing


Tier 3: ML-specific Python
NumPy: broadcasting, vectorization, indexing and slicing, reshaping
Pandas: groupby, merge/join, handling missing values, apply vs vectorized operations
PyTorch basics: tensors, autograd, nn.Module, training loop, Dataset/DataLoader
scikit-learn: pipelines, train/test split, cross-validation, metrics
Memory-efficient practices: batching, generators for large data


Tier 4: Good to know 
Metaclasses, descriptors (rarely, but they come up in senior-style questions)
__slots__, functools (lru_cache, partial, wraps), itertools, collections (defaultdict, Counter, deque)
Modules and packages, __name__ == "__main__"
Testing with pytest, mocking LLM calls
Profiling and performance optimization
