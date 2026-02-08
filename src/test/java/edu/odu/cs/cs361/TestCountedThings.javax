/**
 * 
 */
package edu.odu.cs.cs361;

//import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import static org.hamcrest.MatcherAssert.assertThat; 
import static org.hamcrest.Matchers.*;



/**
 * @author zeil
 *
 */
public class TestCountedThings {

    @Test
    public void testConstructorString() {
        CountedThings<String> ct = new CountedThings<>();
        assertThat(ct.size(), is(0));
        assertThat(ct.countOf("a"), is(0));
        assertThat(ct.iterator().hasNext(), is(false));
    }

    @Test
    public void testAddString() {
        CountedThings<String> ct = new CountedThings<>();
        ct.add("abc");
        ct.add("def");
        ct.add("ghi");
        ct.add("abc");
        ct.add("def");
        ct.add("abc");
        
        assertThat(ct.size(), is(3));
        assertThat(ct.countOf("a"), is(0));
        assertThat(ct.countOf("abc"), is(3));
        assertThat(ct.countOf("def"), is(2));
        assertThat(ct.countOf("ghi"), is(1));

        assertThat(ct, hasItems("abc", "def", "ghi"));

        assertThat(ct.iterator().hasNext(), is(true));
        assertThat(ct.iterator().next(), is(oneOf("abc", "def", "ghi")));
    }

    @Test
    public void testConstructorInteger() {
        CountedThings<Integer> ct = new CountedThings<>();
        assertThat(ct.size(), is(0));
        assertThat(ct.countOf(42), is(0));
        assertThat(ct.iterator().hasNext(), is(false));
    }

    @Test
    public void testAddInteger() {
        CountedThings<Integer> ct = new CountedThings<>();
        ct.add(123);
        ct.add(456);
        ct.add(789);
        ct.add(123);
        ct.add(456);
        ct.add(123);
        
        assertThat(ct.size(), is(3));
        assertThat(ct.countOf(42), is(0));
        assertThat(ct.countOf(123), is(3));
        assertThat(ct.countOf(456), is(2));
        assertThat(ct.countOf(789), is(1));

        assertThat(ct, hasItems(789, 456, 123));

        assertThat(ct.iterator().hasNext(), is(true));
        assertThat(ct.iterator().next(), is(oneOf(123, 456, 789)));
    }


}
