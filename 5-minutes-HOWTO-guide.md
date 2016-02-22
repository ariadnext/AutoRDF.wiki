This page shows you how to started with AutoRDF.

#Compiling from source on Debian or Ubuntu

    apt-get install build-essential cmake librdf0-dev 
    cmake .
    make install

# Write your ontology

We assume here that you already have a working OWL or RDFS file somewhere that defines your ontology.
If not we suggest you start playing with some existing ontology such as FOAF, available at http://xmlns.com/foaf/spec/20140114.rdf