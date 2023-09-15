
# Streams
In Java standard I/O, inputs, and outputs are handled by the so-called streams. A stream is a sequential and contiguous one-way flow of data

Stream I/O operations
* Open an input/output stream associated with a physical device (e.g., file, network, console/keyboard), by constructing an appropriate I/O stream instance.
* Read from the opened input stream until "end-of-stream" is encountered, or write to the opened output stream (and optionally flush the buffered output).
* Close the input/output stream.

Stream classification
* Byte Streams – Java byte streams are the ones that are used to implement the input and output of 8-bit bytes
* Character Streams – Java Character streams are the ones that are used to implement the input and output for 16-bit Unicode

![IO Stream](https://media.geeksforgeeks.org/wp-content/uploads/20191127121553/Java-stream-classification-filetype2.png)

# Stream chaining

The I/O streams are often layered or chained with other I/O streams, for purposes such as buffering, filtering, or data-format conversion (between raw bytes and primitive types). For example, we can layer a BufferedInputStream to a FileInputStream for buffered input, and stack a DataInputStream in front for formatted data input (using primitives such as int, double), as illustrated in the following diagrams.

![https://www3.ntu.edu.sg/home/ehchua/programming/java/images/IO_LayeredInput.png](https://www3.ntu.edu.sg/home/ehchua/programming/java/images/IO_LayeredInput.png)

```java
try (FileInputStream fis = new FileInputStream(filePath);
        InputStreamReader isr = new InputStreamReader(fis, StandardCharsets.UTF_8);
        BufferedReader reader = new BufferedReader(isr)) {

    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    e.printStackTrace();
}    
```


# Buffering
Buffering is a technique used to improve I/O (Input/Output) performance

* **Reducing the Number of System Calls:** 

> Reading or writing data from/to external sources often involves interacting with the operating system, which can be relatively slow. Buffering helps reduce the number of system calls by reading or writing data in larger chunks (buffers) rather than one byte at a time. This reduces the overhead associated with system calls and context switching between the program and the operating system.
* **Minimizing Disk Access:**

> When working with files on disk, reading or writing data in small, non-buffered portions can lead to frequent disk accesses. Disk access is one of the slowest operations in computing. Buffering allows data to be read from or written to the disk in larger, more efficient blocks, reducing the number of times the program needs to access the disk.

* **Smoother Network Communication:**

> In network communication, buffering can smooth out data transmission. Rather than sending each byte individually, data can be accumulated in a buffer and sent as a larger packet, reducing the overhead associated with packet headers and improving network efficiency.

* **Optimizing CPU and Memory Usage**

> Buffering can also help optimize CPU and memory usage. By reading or writing data in larger chunks, the program can reduce the frequency of CPU-intensive I/O operations, allowing the CPU to perform other tasks while waiting for I/O operations to complete.


Some common classes and methods for buffering include:
* BufferedReader and BufferedWriter
* BufferedInputStream and BufferedOutputStream

```java
try (BufferedReader reader = new BufferedReader(new FileReader("input.txt"));
      BufferedWriter writer = new BufferedWriter(new FileWriter("output.txt"))) {

    String line;
    while ((line = reader.readLine()) != null) {
        writer.write(line);
        writer.newLine(); // Add a newline character
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

# Data Streams

* Data streams (DataInputStream and DataOutputStream) allow you to read and write primitive data (such as int, double) and String, rather than individual bytes.

* The DataInputStream and DataOutputStream can be stacked on top of any InputStream and OutputStream to parse the raw bytes so as to perform I/O operations in the desired data format, such as int and double.


```java
DataInputStream in = new DataInputStream(
                        new BufferedInputStream(
                           new FileInputStream("in.dat")));

```

* DataInputStream implements DataInput interface, which provides methods to read formatted primitive data and String, such as:
```java
// 8 Primitives
public final int readInt() throws IOExcpetion;       // Read 4 bytes and convert into int
public final double readDoube() throws IOExcpetion;  // Read 8 bytes and convert into double 
public final byte readByte() throws IOExcpetion;
public final char readChar() throws IOExcpetion;
public final short readShort() throws IOExcpetion;
public final long readLong() throws IOExcpetion;
public final boolean readBoolean() throws IOExcpetion;    // Read 1 byte. Convert to false if zero
public final float readFloat() throws IOExcpetion;
 
public final int readUnsignedByte() throws IOExcpetion;   // Read 1 byte in [0, 255] upcast to int
public final int readUnsignedShort() throws IOExcpetion;  // Read 2 bytes in [0, 65535], same as char, upcast to int
public final void readFully(byte[] b, int off, int len) throws IOException;
public final void readFully(byte[] b) throws IOException;
 
// Strings
public final String readLine() throws IOException;
     // Read a line (until newline), convert each byte into a char - no unicode support.
public final String readUTF() throws IOException;
    // read a UTF-encoded string with first two bytes indicating its UTF bytes length
 
public final int skipBytes(int n)  // Skip a number of bytes
```

# Piped Streams

Pipes in IO provide a link between two threads running in JVM at the same time. So, Pipes are used both as a source and destination.

* PipedInputStream is also piped with PipedOutputStream. So, data can be written using PipedOutputStream and can be written using PipedInputStream.But, using both threads at the same time will create a deadlock for the threads.
* A pipe is said to be broken if a thread that was providing data bytes to the connected piped output stream is no longer alive.

```java
try {
      // Create a PipedInputStream and a PipedOutputStream
      PipedInputStream inputStream = new PipedInputStream();
      PipedOutputStream outputStream = new PipedOutputStream();

      // Connect the input stream to the output stream
      inputStream.connect(outputStream);

      // Create a producer thread that writes data to the output stream
      Thread producerThread = new Thread(() -> {
        try {
          String message = "Hello from the producer!";
          outputStream.write(message.getBytes());
          outputStream.close(); // Signal that we're done writing
        } catch (IOException e) {
          e.printStackTrace();
        }
      });

      // Create a consumer thread that reads data from the input stream
      Thread consumerThread = new Thread(() -> {
        try {
          int data;
          while ((data = inputStream.read()) != -1) {
            System.out.print((char) data);
          }
          inputStream.close(); // Signal that we're done reading
        } catch (IOException e) {
          e.printStackTrace();
        }
      });

      // Start both threads
      producerThread.start();
      consumerThread.start();

      // Wait for both threads to finish
      producerThread.join();
      consumerThread.join();
    } catch (IOException | InterruptedException e) {
      e.printStackTrace();
    }
```

```java
try {
  // Connect the input and output streams
  in.connect(out);

  // Thread for writing to the pipe
  Thread writerThread = new Thread(() -> {
      try {
          // Simulate some data being written
          out.write("Hello, Pipe!".getBytes());
      } catch (IOException e) {
          e.printStackTrace();
      }
  });

  // Thread for reading from the pipe
  Thread readerThread = new Thread(() -> {
      try {
          // Simulate reading data from the pipe
          int data;
          while ((data = in.read()) != -1) {
              System.out.print((char) data);
          }
      } catch (IOException e) {
          e.printStackTrace();
      }
  });

  // Start both threads
  writerThread.start();
  readerThread.start();

  // Wait for both threads to finish
  writerThread.join();
  readerThread.join();
}
catch (IOException | InterruptedException e) {
 e.printStackTrace();
}
```

# Filter Streams
The primary purpose of filter streams is to facilitate data transformation and extraction based on specific criteria or conditions. Here are some common purposes and use cases for filter streams:

* Data Transformation
* Data Filtering
* Data Validation
* Data Aggregation
* Data Cleaning
* Event Processing
* Security and Access Control
* Real-time Data Processing
* Content Filtering
* Search and Information Retrieval
* Monitoring and Logging
* Data Compression

```java
try {
      // Create a FileOutputStream to write data to a file
      FileOutputStream fileOutputStream = new FileOutputStream("output.txt");

      // Wrap the FileOutputStream with a FilterOutputStream for transformation
      FilterOutputStream filterOutputStream = new FilterOutputStream(fileOutputStream) {
          @Override
          public void write(int b) throws IOException {
              // Transform the byte before writing (e.g., convert to uppercase)
              if (Character.isLowerCase(b)) {
                  b = Character.toUpperCase(b);
              }
              super.write(b);
          }
      };

      // Create a PrintWriter for convenience
      PrintWriter writer = new PrintWriter(new OutputStreamWriter(filterOutputStream));

      // Write data to the transformed output stream
      writer.println("This is a simple data transformation example.");
      writer.close();

      // Close the underlying streams
      filterOutputStream.close();
      fileOutputStream.close();

      System.out.println("Data transformation and writing completed.");
  } catch (IOException e) {
      e.printStackTrace();
  }
```

```java
try {
    // Create an input stream to read data
    InputStream inputStream = new FileInputStream("input.txt");

    // Wrap the input stream with a FilterInputStream for filtering
    FilterInputStream filterInputStream = new FilterInputStream(inputStream) {
        @Override
        public int read() throws IOException {
            int data;
            while ((data = super.read()) != -1) {
                if (Character.isAlphabetic(data)) {
                    return data;
                }
            }
            return -1; // End of stream
        }
    };

    // Read and print the filtered data
    int data;
    while ((data = filterInputStream.read()) != -1) {
        System.out.print((char) data);
    }

    // Close the streams
    filterInputStream.close();
    inputStream.close();

} catch (IOException e) {
    e.printStackTrace();
}
```

# Object Serialization

* Data streams (DataInputStream and DataOutputStream) allow you to read and write primitive data (such as int, double) and String, rather than individual bytes. Object streams (ObjectInputStream and ObjectOutputStream) go one step further to allow you to read and write entire objects (such as Date, ArrayList or any custom objects).

* The ObjectInputStream and ObjectOutputStream can be used to serialize an object into a bit-stream and transfer it to/from an I/O streams, via these methods
```java
public final Object readObject() throws IOException, ClassNotFoundException;
public final void writeObject(Object obj) throws IOException;
```

* Object that requires to be serialized must implement java.io.Serializable or java.io.Externalizable interface. Serializable interface is an empty interface (or tagged interface) with nothing declared. Its purpose is simply to declare that particular object is serializable.

# File Handling
* File operations in Java
> Create a File

> Read from a File

> Write to a File

> Delete a File

* File Class Methods
![https://github.com/tuyencaovn/bkit-training/blob/master/SCR-20230915-ho1.png](https://github.com/tuyencaovn/bkit-training/blob/master/SCR-20230915-ho1.png)

* File class and its methods for file and directory handling.

* File attributes, checking file permissions, and file path manipulation.

# Random Access Files
* All the I/O streams covered so far are one-way streams. That is, they are either read-only input streams or write-only output streams. Furthermore, they are all sequential-access (or serial) streams, meant for reading and writing data sequentially. Nonetheless, it is sometimes necessary to read a file record directly as well as modify existing records or insert new records. The class RandomAccessFile provides support for non-sequential, direct (or random) access to a disk file. RandomAccessFile is a two-way stream, supporting both input and output operations in the same stream.

* RandomAccessFile can be treated as a huge byte array. You can use a file pointer (of type long), similar to an array index, to access individual byte or group of bytes in primitive types (such as int and double). The file pointer is located at 0 when the file is opened. It advances automatically for every read and write operation by the number of bytes processed.

![https://www3.ntu.edu.sg/home/ehchua/programming/java/images/IO_RandomAccessFile.png](https://www3.ntu.edu.sg/home/ehchua/programming/java/images/IO_RandomAccessFile.png)

```java
RandomAccessFile f1 = new RandomAccessFile("filename", "r");
RandomAccessFile f2 = new RandomAccessFile("filename", "rw");

public void seek(long pos) throws IOException;
// Positions the file pointer for subsequent read/write operation.
public int skipBytes(int numBytes) throws IOException;
// Moves the file pointer forward by the specified number of bytes.
public long getFilePointer() throws IOException;
// Gets the position of the current file pointer, in bytes, from the beginning of the file.
public long length() throws IOException;
// Returns the length of this file.
```

```java
try {
    // Create or open a random access file for read and write
    RandomAccessFile file = new RandomAccessFile("records.dat", "rw");

    // Write records to the file
    writeRecord(file, 1, "John Doe");

    // Read and display a specific record
    String record2 = readRecord(file, 2);
    System.out.println("Record 2: " + record2);
    // Close the file
    file.close();
} catch (IOException e) {
    e.printStackTrace();
}

private static void writeRecord(RandomAccessFile file, int recordNumber, String data) throws IOException {
    // Calculate the position to write the record
    long position = (recordNumber - 1) * RECORD_SIZE;

    // Move the file pointer to the appropriate position
    file.seek(position);

    // Pad the data to ensure it's of fixed size
    StringBuilder paddedData = new StringBuilder(data);
    while (paddedData.length() < RECORD_SIZE) {
        paddedData.append(" ");
    }

    // Write the padded data to the file
    file.writeUTF(paddedData.toString());
}

private static String readRecord(RandomAccessFile file, int recordNumber) throws IOException {
    long position = (recordNumber - 1) * RECORD_SIZE;
    file.seek(position);
    String data = file.readUTF().trim();
    return data;
}
```

# Console IO
* It is used to read from and write to the console, if one exists.
* Console is primarily a convenience class because most of its functionality is available through System.in and System.out. However, its use can simplify some types of console interactions, especially when reading strings from the console.
* Console supplies no constructors. Instead, a Console object is obtained by calling System.console( )
* It provides methods to read text and password. The java.io.Console class is attached with system console internally.
* Methods: writer, reader, format, printf, readPassword, readLine, flush


# Exception Handling in IO
In Java, exception handling in input and output (I/O) operations is crucial to handle potential errors that can occur while reading from or writing to files, streams, or other I/O sources. Common exceptions that can be encountered during I/O operations include:

* IOException: This is a generic exception that is thrown when an IO operation fails for some reason. It's often the parent class of more specific IO-related exceptions.
* FileNotFoundException: Thrown when an attempt to open a file or a resource fails because the specified file/resource does not exist.
* EOFException: This stands for "End of File Exception" and is thrown when an attempt to read beyond the end of a file is made.
* FileAlreadyExistsException: Thrown when you try to create a file, but a file with the same name already exists.

Closing streams is crucial in Java to ensure proper resource management and prevent resource leaks. Failing to close streams can lead to a range of issues, including data corruption, memory leaks, and potential security vulnerabilities. The try-with-resources statement improves the process of closing streams and other resources.

# Compression
The classes ZipInputStream and ZipOutputStream (in package java.util) support reading and writing of compressed data in ZIP format. The classes GZIPInputStream and GZIPOutputStream (in package java.util) support reading and writing of compressed data in GZIP format.

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.zip.GZIPInputStream;

public class GZIPDecompressionExample {
    public static void main(String[] args) {
        String compressedFile = "compressed.gz"; // Replace with the path to your compressed file
        String decompressedFile = "decompressed.txt"; // Replace with the path where you want to save the decompressed file
        
        try {
            FileInputStream fileInputStream = new FileInputStream(compressedFile);
            GZIPInputStream gzipInputStream = new GZIPInputStream(fileInputStream);
            FileOutputStream fileOutputStream = new FileOutputStream(decompressedFile);
            
            byte[] buffer = new byte[1024];
            int bytesRead;
            
            while ((bytesRead = gzipInputStream.read(buffer)) != -1) {
                fileOutputStream.write(buffer, 0, bytesRead);
            }
            
            gzipInputStream.close();
            fileOutputStream.close();
            
            System.out.println("File decompressed successfully.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

# Charsets and Encoding
* Java internally stores characters (char type) in a 16-bit UCS-2 character set. But the external data source/sink could store characters in another character set (e.g., US-ASCII, ISO-8859-x, UTF-8, UTF-16, and many others), in a fixed length of 8-bit or 16-bit, or in a variable length of 1 to 4 bytes. The FileReader/FileWriter introduced earlier uses the default charset for decoding/encoding, resulting in non-portable programs

* Encoding is commonly used when working with input and output operations, such as reading from or writing to files, network streams, or communication protocols that use byte-based data.

```java
String text = "Hello, World!";
byte[] utf8Bytes = text.getBytes(StandardCharsets.UTF_8);

byte[] utf8Bytes = ...; // Load bytes from a source
String decodedText = new String(utf8Bytes, StandardCharsets.UTF_8);
```
* To choose the charset, you need to use InputStreamReader and OutputStreamWriter. InputStreamReader and OutputStreamWriter are considered to be byte-to-character "bridge" streams.
```java
public InputStreamReader(InputStream in)   // Use default charset
public InputStreamReader(InputStream in, String charsetName) throws UnsupportedEncodingException
public InputStreamReader(InputStream in, Charset cs)
```

```java
public static void main(String[] args) {
        String content = "Hello, World! 你好, 世界!";
        String filePath = "output.txt";
        String charsetName = "UTF-8"; // Specify the character encoding

        try (FileOutputStream fileOutputStream = new FileOutputStream(filePath);
             OutputStreamWriter outputStreamWriter = new OutputStreamWriter(fileOutputStream, StandardCharsets.UTF_8)) {

            // Writing characters to the file
            outputStreamWriter.write(content);

            System.out.println("File written successfully.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

# Performance Tips
Best practices for IO operations.

* Use Buffered I/O
* Close Resources Properly
* Use the NIO Package
* Avoid String Concatenation
* Handle Exceptions Gracefully
* Use Proper Character Encoding
* Check for File Existence
* Use Proper Path Handling
* Implement Proper Error Handling
* Consider Performance Impact
* Monitor Resource Usage
* Validate Input Data

