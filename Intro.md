# Introduction

The aim of nlglib is to create an open source python library for natural language generation. The current release (0.1.0) contains limited support for generation of text from first order logic. The package `nlglib.microplanning` contains structures for creating sentences (similar to [SimpleNLG](https://github.com/simplenlg/simplenlg)). There is a package for realisation which uses the SimpleNLG server to do the actual realisation. You can provide the simplenlg jar file path and start a local server or you are welcome to use 'roman.kutlak.info' with port 40000 for English and port 40001 for Spanish (using [SimpleNLG-ES](https://github.com/citiususc/SimpleNLG-ES) - my fork).

# Examples

### 1

    from nlglib.microplanning import *
    from nlglib.realisation.simplenlg import Realiser
    
    if __name__ == '__main__':
        realiser = Realiser(host='roman.kutlak.info')
        s = Clause('SimpleNLG', 'be', 'awesome!')
        print(realiser(s))
        # SimpleNLG is awesome!

### 2

    from nlglib.microplanning import *
    from nlglib.realisation.simplenlg import Realiser
    from nlglib.features import TENSE
    
    
    if __name__ == '__main__':
        realiser = Realiser(host='roman.kutlak.info')
        s = Clause('Python', VP('make', 'this library', 'easy to use'))
        s[TENSE] = TENSE.future
        print(realiser(s))
        # Python will make this library easy to use.
    
For more examples, see the "examples" folder in the repository.
