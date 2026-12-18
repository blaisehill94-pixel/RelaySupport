# Relay Support

**Local AI. Searchable documents. Answers with sources.**

Relay Support is a Windows AI document assistant and customer support chatbot built for independent evaluation and business knowledge-base demonstrations. It uses retrieval-augmented generation (RAG) and runs inference locally without a mandatory paid AI API.

## Downloads

[View releases and download options](https://github.com/blaisehill94-pixel/RelaySupport/releases)

The V11.0.3 preview is being prepared for public distribution.

| Package | Approximate size | Purpose |
| --- | ---: | --- |
| Portable ZIP | 638 MiB | Recommended for evaluation; extract and run |
| Standard Windows installer | 63 MiB | Downloads or imports AI models on first run |
| Offline installer | 613 MiB | Includes AI model weights |

## Quick start

1. Download the portable ZIP from Releases when available.
2. Extract all files to a writable folder.
3. Open `RelaySupport.exe`.
4. Select **Start local AI**, then open **Playground**.
5. Try the fictional example knowledge base or upload non-sensitive test documents.

Keep the launcher open while using the demo.

## Features

- Local question answering with document citations and passage inspection.
- Support for eleven document formats.
- Semantic and keyword retrieval.
- CPU inference with a compact Qwen2.5 0.5B Instruct model and Nomic embeddings.
- Windows desktop launcher and browser interface.
- Model download and offline import.

## Requirements and limitations

Windows x64. The development build was tested on an 8 GB laptop using CPU inference; this is not a certified minimum specification. Optional GPU acceleration has not been independently qualified. The preview is unsigned and Windows may display SmartScreen warnings. Verify the download and its published SHA-256 checksum before running.

Use fictional or non-sensitive data only. Answers and citations may be incomplete or incorrect. Clean-machine installer testing, independent security assessment and public hosting are pending. No production security certification is claimed.

## Feedback

Report reproducible bugs using [GitHub Issues](https://github.com/blaisehill94-pixel/RelaySupport/issues). Do not include confidential documents, credentials or personal information.

## Licensing and third-party components

Relay Support's original application source is private. The public repository is for product information and distribution; it is not an open-source release. Third-party components retain their own licenses. Review the license notices supplied with each package.

- [Qwen2.5 0.5B Instruct GGUF](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF)
- [Nomic Embed Text v1.5 GGUF](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5-GGUF)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)

This is an independent portfolio project, not a commissioned client product.
