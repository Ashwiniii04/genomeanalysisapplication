# Genome Analysis App

A Java Swing-based desktop application for analyzing DNA sequences in FASTA format. This tool provides comprehensive genomic analysis including nucleotide statistics, ORF detection, codon usage analysis, mutation detection, and GC skew visualization.

## Features

- **Genome Statistics**: Calculate nucleotide composition (A, T, G, C) and GC/AT percentages
- **ORF Detection**: Identify Open Reading Frames (start codon ATG to stop codons TAA/TAG/TGA)
- **Codon Usage Analysis**: Generate codon frequency tables
- **Mutation Detection**: Compare sample genomes against a reference to identify substitutions
- **GC Skew Plot**: Visualize GC skew across the genome to identify replication origins and strand biases

## Requirements

- Java Development Kit (JDK) 8 or higher
- No external dependencies required (uses standard Java Swing)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/genome-analysis-app.git
cd genome-analysis-app
```

2. Compile the Java file:
```bash
javac GenomeAnalysisApp.java
```

3. Run the application:
```bash
java GenomeAnalysisApp
```

## Usage

### Input Format

The application accepts DNA sequences in FASTA format:

**Reference Genome** (left panel):
```
>Reference_Sequence
ATGCGATCGATCGATCGTAGCTAGCTAGCTAG
```

**Sample Genomes** (right panel - can include multiple sequences):
```
>Sample_1
ATGCGATCGATCGATCGTAGCTAGCTAGCTAG
>Sample_2
ATGCGATCGATCGATCGTAGCTAGCTAGCTAG
```

### Steps

1. Launch the application
2. Paste your reference genome in the left text area (FASTA format)
3. Paste one or more sample genomes in the right text area (FASTA format)
4. Click "Analyze Genome"
5. View results in the tabbed interface

### Results Tabs

1. **Genome Statistics**: Displays sequence ID, length, nucleotide counts, and GC/AT percentages
2. **ORFs**: Lists all detected open reading frames
3. **Codon Usage**: Shows frequency of each codon in the sequence
4. **Mutations**: Identifies and lists all substitutions between reference and sample genomes
5. **GC Skew Plot**: Graphical visualization of GC skew across the genome

## How It Works

### GC Skew Calculation

GC skew is calculated as: `(G - C) / (G + C)` over a sliding window (default: 50 bp)

- **Positive values**: G-rich regions (typically leading strand)
- **Negative values**: C-rich regions (typically lagging strand)
- **Zero crossings**: May indicate replication origin or terminus

### ORF Detection

The application scans for sequences that:
1. Start with ATG (methionine start codon)
2. End with TAA, TAG, or TGA (stop codons)
3. Maintain the reading frame (triplets)

### Mutation Detection

Compares reference and sample sequences position-by-position to identify nucleotide substitutions.

## Example Use Cases

- **Bacterial genome analysis**: Identify replication origins via GC skew
- **Gene finding**: Detect potential protein-coding regions
- **Comparative genomics**: Compare multiple strains or variants
- **Codon bias studies**: Analyze codon usage patterns
- **Mutation screening**: Identify genetic variations

## Screenshot
<img width="1374" height="837" alt="image" src="https://github.com/user-attachments/assets/24507812-37d1-46a2-9f94-1c7ed24e2b06" />
<img width="1571" height="742" alt="image" src="https://github.com/user-attachments/assets/6cfe2946-e2eb-40e0-8bd4-47acf229e923" />



## File Structure
```
genome-analysis-app/
├── GenomeAnalysisApp.java    # Main application source code
├── README.md                  # This file
```

## Technical Details

- **Language**: Java
- **GUI Framework**: Swing
- **Architecture**: Multi-class design with InputWindow, ResultWindow, and GCSkewPanel
- **Data Structures**: LinkedHashMap for sequence storage, DefaultTableModel for results

## Limitations

- Only processes DNA sequences (ATGC nucleotides)
- Non-standard nucleotides are removed during parsing
- Mutation detection only identifies substitutions (not insertions/deletions)
- Memory usage scales with genome size

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## Future Enhancements

- [ ] Add support for insertions and deletions (indels)
- [ ] Export results to CSV/Excel
- [ ] Multiple sequence alignment
- [ ] Phylogenetic tree generation
- [ ] Support for RNA sequences
- [ ] Advanced statistical analyses
- [ ] Batch processing mode

## Author

Created with passion for bioinformatics and genomics research.

## Acknowledgments

- Inspired by common bioinformatics analysis workflows
- Built using Java Swing for cross-platform compatibility


**Note**: This tool is for educational and research purposes. For production genomics analysis, consider specialized bioinformatics pipelines.
