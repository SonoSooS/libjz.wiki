# Register usage in Java mode

In Java mode, almost all registers are remapped to the Jazelle hardware, as seem in the table below:

<table>
    <tr>
        <th>Register</th>
        <th>Usage</th>
    </tr>
    <tr>
        <td align="right">r0<br/>r1<br/>r2<br/>r3</td>
        <td>
            Stack cache<br/>
            <br/>
            Java stack is temporarily stored in this bank<br/>
            to reduce memory access.
        </td>
    </tr>
    <tr>
        <td align="right">r4</td>
        <td>
            Local variable 0 cache (<code>this</code> reference in some cases)<br/>
            <br/>
            Check the instruction table to see<br/>
            which instructions modify this register.
        </td>
    </tr>
    <tr>
        <td align="right">r5</td>
        <td>
            Vector table register<br/>
            <br/>
            Check the r5 handler table page<br/>
            to properly setup this register.
        </td>
    </tr>
    <tr>
        <td align="right">r6</td>
        <td>
            Stack bottom register<br/>
            <br/>
            Push: <code>[r5++] = value</code>
            Pop:  <code>value = [--r5]</code>
        </td>
    </tr>
    <tr>
        <td align="right">r7</td>
        <td>
            Locals pointer<br/>
            <br/>
            Check the instructions table page<br/>
            to see how to synchronize this with <code>r4</code>
        </td>
    </tr>
    <tr>
        <td align="right">r8</td>
        <td>Unused ?</td>
    </tr>
    <tr>
        <td align="right"><i>r9</i><br/><i>r10</i><br/><i>r11</i></td>
        <td>Not used by the Jazelle hardware, so it's free to use</td>
    </tr>
    <tr>
        <td align="right">r12</td>
        <td>
            Mostly unused, but some Java instructions corrupt this<br/>
            <br/>
            <strong>TODO: flag naughty instructions in instruction table if my memory is correct</strong>
        </td>
    </tr>
    <tr>
        <td align="right"><i>SP</i></td>
        <td>Not used by the Jazelle hardware</td>
    </tr>
    <tr>
        <td align="right">LR</td>
        <td>Java PC when entering or exiting Java state</td>
    </tr>
    <tr>
        <td align="right">PC</td>
        <td>
            Java PC during Java bytecode execution<br/>
            <br/>
            Observed Java PC on CPU exception.<br/>
            <strong>TODO: double check if memory serves correct</strong>
        </td>
    </tr>
</table>