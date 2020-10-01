# Introduction

Several demo programs can be leveraged to tour the current capabilities in spaGo. The list of the current demos now follows.

* [Named Entities Recognition](#named-entities-recognition-demo)
* [Import a Pre-Trained Model](#import-a-pre-trained-model-demo)
* [Question Answering](#question-answering-demo)
* [Masked Language Model](#masked-language-model-demo)

## Build

To build all of the demos, move into the spaGO directory, and run the following command.

```console
GOARCH=amd64 go build -o bert_server cmd/bert/main.go \
    && go build -o ner-server cmd/ner/main.go \
    && go build -o huggingface_importer cmd/huggingfaceimporter/main.go 
```

If the command is successful you should find several executables called `bert_server`, `ner-server`, and `huggingface_importer` in the same folder.

The Docker image can be built like this.

```console
docker build -t spago:main . -f Dockerfile
```

# Named Entities Recognition (Demo)

To evaluate the usability of spaGO in NLP, I began experimenting with a basic task such as sequence labeling applied to [Named Entities Recognition (NER)](https://en.wikipedia.org/wiki/Named-entity_recognition).

I felt the need to achieve gratification as quickly as possible, so I opted to use the state-of-the-art pre-trained model released with the [Flair](https://github.com/flairNLP/flair) library, instead of training one from scratch.

You got it, I wrote a program to import the parameters (weights and bias) of Flair into spaGO structures. I'll make it available soon, now it's a bit chaotic.

Currently, the following pre-trained models have been converted and are available:

| Name | Task | Training Dataset | Accuracy |
| -------------    | ------------- |------------- |------------- |
| goflair-en-ner-conll03-v0.4 | 4-class Named Entity Recognition |  Conll-03  |  **93.03** (F1) |
| goflair-en-ner-fast-conll03-v0.4 | 4-class Named Entity Recognition |  Conll-03  |  **92.75** (F1) |
| goflair-en-ner-ontonotes-fast-v0.4 | [18-class](https://spacy.io/api/annotation#named-entities) Named Entity Recognition |  Ontonotes  |  **89.27** (F1) 
| goflair-ner-multi-fast | 4-class Named Entity Recognition |  Conll-03 (en, de, du, es)  |  **87.91**  (average F1) |
| goflair-fr-ner-wikiner-0.4 | 4-class Named Entity Recognition |  WikiNER-fr  |  ?  (average F1) |

In particular, the model `goflair-ner-multi-fast`  also kind of works for languages it was not trained on, such as French.

## Run

You must indicate the directory that contains the spaGO neural models. Reasonably, you don't have this folder yet, so you can create a new one, for example:

```console
mkdir ~/.spago 
```

Now run the `ner-server` indicating a port, the directory of the models, and the model name (see the table above).

Example: 
 
```console
./ner-server server --models ~/.spago --model-name=goflair-en-ner-fast-conll03-v0.4 --tls-disable
```

It should print:

```console
TLS Cert path is /etc/ssl/certs/spago/server.crt
TLS private key path is /etc/ssl/certs/spago/server.key
Fetch model from `https://dl.dropboxusercontent.com/s/rxf80quo1i64d83/goflair-en-ner-fast-conll03-v0.4.tar.gz?dl=0`
Downloading... 278 MB complete     
Extracting compressed model... ok
Loading model parameters from `~/.spago/goflair-en-ner-fast-conll03-v0.4/model.bin`... ok
Start non-TLS server listening on 0.0.0.0:1987.
```

At the first execution, the program downloads the required model, if available. For successive executions, it uses the previously downloaded model.

The Docker version of the demo can be run like this. (Note that TLS is not disabled this time.)

```console
docker run --rm -it -p:1987:1987 -v ~/.spago:/tmp/spago spago:main ./ner-server server --models=/tmp/spago --model-name=goflair-en-ner-fast-conll03-v0.4
```

## API

You can test the API from command line with curl:

```console
curl -k -d '{"options": {"mergeEntities": true, "filterNotEntities": true}, "text": "Mark Freuder Knopfler was born in Glasgow, Scotland, to an English mother, Louisa Mary, and a Jewish Hungarian father, Erwin Knopfler. He was the lead guitarist, singer, and songwriter for the rock band Dire Straits"}' -H "Content-Type: application/json" "https://127.0.0.1:1987/analyze?pretty"
```

It should print:

```json
{
    "tokens": [
        {
            "text": "Mark Freuder Knopfler",
            "start": 0,
            "end": 21,
            "label": "PER"
        },
        {
            "text": "Glasgow",
            "start": 34,
            "end": 41,
            "label": "LOC"
        },
        {
            "text": "Scotland",
            "start": 43,
            "end": 51,
            "label": "LOC"
        },
        {
            "text": "English",
            "start": 59,
            "end": 66,
            "label": "MISC"
        },
        {
            "text": "Louisa Mary",
            "start": 75,
            "end": 86,
            "label": "PER"
        },
        {
            "text": "Jewish",
            "start": 94,
            "end": 100,
            "label": "MISC"
        },
        {
            "text": "Hungarian",
            "start": 101,
            "end": 110,
            "label": "MISC"
        },
        {
            "text": "Erwin Knopfler",
            "start": 119,
            "end": 133,
            "label": "PER"
        },
        {
            "text": "Dire Straits",
            "start": 203,
            "end": 215,
            "label": "ORG"
        }
    ]
}
```

## gRPC Client

You can test the API from command line using the built-in gRPC client:

```console
./ner-server client analyze --merge-entities=true --filter-non-entities=true --text="Mark Freuder Knopfler was born in Glasgow, Scotland, to an English mother, Louisa Mary, and a Jewish Hungarian father, Erwin Knopfler. He was the lead guitarist, singer, and songwriter for the rock band Dire Straits"
```

It should print:

```yaml
tokens:
- text: Mark Freuder Knopfler
  start: 0
  end: 21
  label: PER
- text: Glasgow
  start: 34
  end: 41
  label: LOC
- text: Scotland
  start: 43
  end: 51
  label: LOC
- text: English
  start: 59
  end: 66
  label: MISC
- text: Louisa Mary
  start: 75
  end: 86
  label: PER
- text: Jewish
  start: 94
  end: 100
  label: MISC
- text: Hungarian
  start: 101
  end: 110
  label: MISC
- text: Erwin Knopfler
  start: 119
  end: 133
  label: PER
- text: Dire Straits
  start: 203
  end: 215
  label: ORG
took: 899
```

# Import a Pre-Trained Model (Demo)

spaGO allows you either to use a model in the inference phase or to train one from scratch, or fine-tune it.
However, training a language model (i.e. the transformer objective) to get competitive results can become prohibitive.
This applies in general, but even more so with spaGO as it does not currently use the GPU :scream:

Pre-trained transformer models fine-tuned for question-answering exist for several languages and are publicly hosted on the [Hugging Face models repository](https://huggingface.co/models). Particularly, these exist for BERT and ELECTRA, the two types of transformers currently supported by spaGO.

To import a pre-trained model, run the `hugging_face_importer` indicating both the model name you'd like to import (including organization), and a local directory where to store all your models.

## Run

Example: 

```console
./hugging_face_importer --model=deepset/bert-base-cased-squad2 --repo=~/.spago 
```

At the end of the process, you should see:

```console
Serializing model to "~/.spago/deepset/bert-base-cased-squad2/spago_model.bin"... ok
Cool! 🤗 transformer has been successfully converted!
```

The Docker version of the demo can be run like this.

```console
docker run --rm -it -v ~/.spago:/tmp/spago spago:main ./hugging_face_importer --model=deepset/bert-base-cased-squad2 --repo=/tmp/spago
```

# Question Answering (Demo)

<div style="text-align:center"><img src="https://github.com/nlpodyssey/spago/blob/main/assets/screenshot_spago_api_qa.png" /></div>

Until recently, question-answering was considered a complex task. Today you can get good results with just a [linear layer](https://github.com/nlpodyssey/spago/blob/main/pkg/nlp/transformers/bert/spanclassifier.go#L25) on top of the transformer's encoding. Transformers are a recent trend in natural language processing. They are auto-regressive models trained in an unsupervised manner on huge amounts of text to assimilate human language patterns. In other words, they are [super-parrots](https://medium.com/@ElementalCognition/can-super-parrots-ever-achieve-language-understanding-8307dfd3e87c). Although I do not believe that this is the right way to solve the problem of language processing - at least not alone - I have to admit that their power is extraordinary. 

No more talk. Here's how to test a question-answering system based on BERT, the first Transformer.

## Run

If you followed the import step above, now you should see the directory `~/.spago/deepset/bert-base-cased-squad2` containing the original Hugging Face files plus the files generated by spaGO: `spago_model.bin` and `embeddings_storage`. 

Run the `bert_server` indicating a port and the model path (NOT the model file).

Example: 
 
```console
./bert_server server --model=~/.spago/deepset/bert-base-cased-squad2 --tls-disable
```

It should print:

```console
TLS Cert path is /etc/ssl/certs/spago/server.crt
TLS private key path is /etc/ssl/certs/spago/server.key
Start loading pre-trained model from "~/.spago/deepset/bert-base-cased-squad2"
[1/3] Loading configuration... ok
[2/3] Loading vocabulary... ok
[3/3] Loading model weights... ok
Config: {HiddenAct:gelu HiddenSize:768 IntermediateSize:3072 MaxPositionEmbeddings:512 NumAttentionHeads:12 NumHiddenLayers:12 TypeVocabSize:2 VocabSize:28996}
Start TLS server listening on 0.0.0.0:1987.
```

The Docker version of the demo can be run like this. (Note that TLS is not disabled this time.)

```console
docker run --rm -it -p 1987:1987 -v ~/.spago:/tmp/spago spago:main ./bert_server server --model=/tmp/spago/deepset/bert-base-cased-squad2
```

## API

You can easily test the API with the command line using curl.

Set a PASSAGE and a couple of QUESTIONS as environment variables:

```console
PASSAGE="BERT is a technique for NLP developed by Google. BERT was created and published in 2018 by Jacob Devlin and his colleagues from Google."
QUESTION1="Who is the author of BERT?"
QUESTION2="When was BERT created?"
```

To get the answer to the first question, execute:

```console
curl -k -d '{"question": "'"$QUESTION1"'", "passage": "'"$PASSAGE"'"}' -H "Content-Type: application/json" "https://127.0.0.1:1987/answer?pretty"
```

It should print:

```json
{
    "answers": [
        {
            "text": "Jacob Devlin",
            "start": 91,
            "end": 103,
            "confidence": 0.9641588621246571
        }
    ]
}
```

To get the answer to the second question, execute:

```console
curl -k -d '{"question": "'"$QUESTION2"'", "passage": "'"$PASSAGE"'"}' -H "Content-Type: application/json" "https://127.0.0.1:1987/answer?pretty"
```

It should print:

```json
{
    "answers": [
        {
            "text": "2018",
            "start": 83,
            "end": 87,
            "confidence": 0.9924210921706913
        }
    ]
}
```

## gRPC Client

You can easily test the API with the command line using the build-in gRPC client.

```console
./bert_server client answer --passage="$PASSAGE" --question="$QUESTION1"
```

It should print:

```yaml
answers:
- text: Jacob Devlin
  start: 91
  end: 103
  confidence: 0.9641588621246571
took: 1513
```

# Masked Language Model (Demo)

In short, a Masked Language Model (MLM) is a fill-in-the-blank task, where the objective is to use the context words surrounding a `[MASK]` token to try to predict what that `[MASK]` word should be.

We're going to use `BERT` here too, so make sure you've followed the steps of building, importing a model, and starting the server as described in the `Demo for Question Answering` section.

To perform MLM it is necessary that the underlying model contains all the necessary neural layers (read [this](https://github.com/nlpodyssey/spago/issues/14#issuecomment-646472428) for more info). My advice is to start with the base BERT English model trained by Hugging Face (exact name for the import: `bert-base-cased`).

## Run

```console
./bert_server server --model=~/.spago/deepset/bert-base-cased-squad2 --tls-disable
```

The Docker version of the demo can be run like this. (Note that TLS is not disabled this time.)

```console
docker run --rm -it -p 1987:1987 -v ~/.spago:/tmp/spago spago:main ./bert_server server --model=/tmp/spago/deepset/bert-base-cased-squad2
```

## API

To test the API, execute:

```
curl -k -d '{"text": "[MASK] is the most important thing in marriage"}' -H "Content-Type: application/json" "http://127.0.0.1:1987/predict?pretty"
```

It should print:

```
{
    "tokens": [
        {
            "text": "Love",
            "start": 0,
            "end": 6,
            "label": "PREDICTED"
        }
    ],
    "took": 89
}
```

(You're so sweet, BERT :heart:)

You can experiment with more `[MASK]` tokens, and the model will generate the most likely substitution for each. Keep in mind that the more tokens are masked the less context is usable and therefore the accuracy may drop.

You can even mix several languages in the same sentence using a multi-lingual model (exact name for the import: `bert-base-multilingual-cased`).

For example:

```console
curl -k -d '{"text": "Io sono italiano quindi parlo [MASK] , but as soon as I am with my German colleagues I switch to [MASK] ."}' -H "Content-Type: application/json" "http://127.0.0.1:1987/predict?pretty"
```

It should print:

```json
{
    "tokens": [
        {
            "text": "italiano",
            "start": 30,
            "end": 36,
            "label": "PREDICTED"
        },
        {
            "text": "English",
            "start": 97,
            "end": 103,
            "label": "PREDICTED"
        }
    ],
    "took": 469
}
```

Cool! Isn't it? Actually, it doesn't always work that well. I tested a few sentences before I found one that made sense :)

## gRPC Client

To test the API using the built-in gRPC client, execute:

```console
./bert_server client predict --text="[MASK] is the most important thing in marriage"
```

It should print:

```yaml
tokens:
- text: '[PAD]'
  start: 0
  end: 6
  label: PREDICTED
took: 402
```
