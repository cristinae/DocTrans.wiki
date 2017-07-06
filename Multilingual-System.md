# Corpus

TED corpus en-de-ro-it-nl

## Polytopic models

Mallet on the intersection of the TED corpora in the 5 languages with parameters:
	
	private int numTopics = 100;
	private float alpha =  0.1f; 
	private int iters = 2000;
	// optimisation
	private int interval =  10;
	private int burning =  20;

Should I try the union?