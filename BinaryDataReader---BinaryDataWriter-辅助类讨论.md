# `BinaryDataReader` / `BinaryDataWriter` 辅助类

这是 AxmlSerializer 于 Java `InputStream` / `OutputStream` 交互的所有方式（类似 `java.io.DataInput`） -- 以一种类似 ES6 DataView 的方式抽象构建基于某种固定模式（二进制字符串、二进制整数、二进制浮点...）的 AXML 二进制文件

```java
import java.io.DataInput;
import java.io.IOException;

abstract public class DataInputDelegate implements DataInput {
    protected final DataInput mDelegate;

    public DataInputDelegate(DataInput delegate) {
        this.mDelegate = delegate;
    }

    public int skipBytes(int n) throws IOException {
        return mDelegate.skipBytes(n);
    }

    public int readUnsignedShort() throws IOException {
        return mDelegate.readUnsignedShort();
    }

    public int readUnsignedByte() throws IOException {
        return mDelegate.readUnsignedByte();
    }

    public String readUTF() throws IOException {
        return mDelegate.readUTF();
    }

    public short readShort() throws IOException {
        return mDelegate.readShort();
    }

    public long readLong() throws IOException {
        return mDelegate.readLong();
    }

    public String readLine() throws IOException {
        return mDelegate.readLine();
    }

    public int readInt() throws IOException {
        return mDelegate.readInt();
    }

    public void readFully(byte[] b, int off, int len) throws IOException {
        mDelegate.readFully(b, off, len);
    }

    public void readFully(byte[] b) throws IOException {
        mDelegate.readFully(b);
    }

    public float readFloat() throws IOException {
        return mDelegate.readFloat();
    }

    public double readDouble() throws IOException {
        return mDelegate.readDouble();
    }

    public char readChar() throws IOException {
        return mDelegate.readChar();
    }

    public byte readByte() throws IOException {
        return mDelegate.readByte();
    }

    public boolean readBoolean() throws IOException {
        return mDelegate.readBoolean();
    }
}
```

它的目标不是可重用，但是，我们依然希望它可重用。

这个类还必须扩展这些方法

```java
import java.io.DataInput;
import java.io.DataInputStream;
import java.io.IOException;
import java.io.InputStream;

public class ExtDataInput extends DataInputDelegate {
    public ExtDataInput(InputStream in) {
        this((DataInput) new DataInputStream(in));
    }

    public ExtDataInput(DataInput delegate) {
        super(delegate);
    }

    public int[] readIntArray(int length) throws IOException {
        int[] array = new int[length];
        for (int i = 0; i < length; i++) {
            array[i] = readInt();
        }
        return array;
    }

    public void skipInt() throws IOException {
        skipBytes(4);
    }

    public void skipCheckInt(int expected) throws IOException {
        int got = readInt();
        if (got != expected) {
            throw new IOException(String.format(
                    "Expected: 0x%08x, got: 0x%08x", expected, got));
        }
    }

    public void skipCheckShort(short expected) throws IOException {
        short got = readShort();
        if (got != expected) {
            throw new IOException(String.format(
                    "Expected: 0x%08x, got: 0x%08x", expected, got));
        }
    }

    public void skipCheckByte(byte expected) throws IOException {
        byte got = readByte();
        if (got != expected) {
            throw new IOException(String.format(
                    "Expected: 0x%08x, got: 0x%08x", expected, got));
        }
    }

    public void skipCheckChunkTypeInt(int expected, int possible) throws IOException {
        int got = readInt();

        if (got == possible || got < expected) {
            skipCheckChunkTypeInt(expected, -1);
        } else if (got != expected) {
            throw new IOException(String.format("Expected: 0x%08x, got: 0x%08x", expected, got));
        }
    }

    /**
     * The general contract of DataInput doesn't guarantee all the bytes requested will be skipped
     * and failure can occur for many reasons. We override this to try harder to skip all the bytes
     * requested (this is similar to DataInputStream's wrapper).
     */
    public final int skipBytes(int n) throws IOException {
        int total = 0;
        int cur = 0;

        while ((total < n) && ((cur = (int) super.skipBytes(n - total)) > 0)) {
            total += cur;
        }

        return total;
    }

    public String readNullEndedString(int length, boolean fixed)
            throws IOException {
        StringBuilder string = new StringBuilder(16);
        while (length-- != 0) {
            short ch = readShort();
            if (ch == 0) {
                break;
            }
            string.append((char) ch);
        }
        if (fixed) {
            skipBytes(length * 2);
        }

        return string.toString();
    }
}
```

这些（都面向对象封装在 BinaryDataReader 里了）

```java
    public static final void readCheckType(InputStream stream, int expectedType) throws IOException {
        int type = readInt(stream);
        if (type != expectedType) {
            throw new IOException(
                    "Expected chunk of type 0x" + Integer.toHexString(expectedType) +
                            ", read 0x" + Integer.toHexString(type) + ".");
        }
    }

    public static final int[] readIntArray(InputStream stream, int elementCount) throws IOException {
        int[] result = new int[elementCount];
        for (int i = 0; i != elementCount; ++i) {
            result[i] = readInt(stream);
        }
        return result;
    }

    public static final int readInt(InputStream stream) throws IOException {
        return readInt(stream, 4);
    }

    public static final int readShort(InputStream stream) throws IOException {
        return readInt(stream, 2);
    }

    public static final String readString(InputStream stream) throws IOException {
        int length = readShort(stream);
        StringBuilder builder = new StringBuilder(length);
        for (int i = 0; i != length; ++i) {
            builder.append((char) readShort(stream));
        }
        readShort(stream);
        return builder.toString();
    }

    public static final int readInt(InputStream stream, int length) throws IOException {
        int result = 0;
        for (int i = 0; i != length; ++i) {
            int b = stream.read();
            if (b == -1) {
                throw new EOFException();
            }
            result |= (b << (i * 8));
        }
        return result;
    }
```

这覆盖了 axmlparser 项目的 DataInputDelegate、ExtDataInput、ReadUtil 类