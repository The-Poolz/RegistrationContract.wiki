<table>
<thead>
<tr>
<th align="center">functions</th>
<th>events</th>
<th>links</th>
<th>topics</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><b>SetFeeToken</b></td>
<td align="left"><pre>
<b>if token reserve is 0 and FeeToken is not zero</b>
   TransferOut(uint256 Amount, address To, address Token)
<br>
NewFeeToken(address NewFeeToken, address OldFeeToken)</pre>
<td><a href="https://testnet.bscscan.com/tx/0x432e2d652d55e27b6612e368f287fa9c30b5d24632a07ab52f22bf143f0cd746#eventlog">SetFeeToken</a></td>
<td>
    NewFeeToken: 0x2a649a96ed014013ba4748bc2952462a2adb0707fb5a2f30ff1f9041425f168f
</td>
</tr>
<tr>
<td align="center"><b>SetFeeAmount</b></td>
<td align="left"><pre>
    NewFeeAmount(uint256 NewFeeAmount, uint256 OldFeeAmount)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xc23988f49603d509593b018ecc3e89a9f33bebdb9454a715905ad4408a058839#eventlog">SetFeeAmount</a></td>
<td>
    NewFeeAmount: 0x9d7f8f903b5290796d6b981141519d69dacf3b8bc9d0a19fabd782e73e886191
</td>
</tr>
<tr>
<td align="center"><b>Pause</b></td>
<td align="left"><pre>
       Paused(address account)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x2d2ec612ded35c4213e17f72e9bc15c67007b801784dfd5da359446584e81aa4#eventlog">Pause</a></td>
<td>
    Paused: 0x62e78cea01bee320cd4e420270b5ea74000d11b0c9f74754ebdbfc544b05a258
</td>
</tr>
<tr>
<td align="center"><b>Unpause</b></td>
<td align="left"><pre>
       Unpaused(address account)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x1c43994dfeaac26f11051827b99cbab76010d7b0623e82278e7ea36037d5663a#eventlog">Unpause</a></td>
<td>
    Unpaused: 0x5db9ee0a495bf2e6ff9c91a7834c1ba4fdd244a5e8aa4e537bd38aeae4b073aa
</td>
</tr>
<tr>
<td align="center"><b>DeactivatePool</b></td>
<td align="left"><pre>
       RegistrationPoolDeactivated(uint256 PoolId)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xd06134ea0721086b57f2a6860f1720f39fe5f08c200ddbb4cae56fc56bd99c26#eventlog">DeactivatePool</a></td>
<td>
    RegistrationPoolDeactivated: 0xb1df4c80c5e68c00df5906eafbf0f0e76a245ec0d94f39a3ac5a019bc745c46a
</td>
</tr>
<tr>
<td align="center"><b>ActivatePool</b></td>
<td align="left"><pre>
       RegistrationPoolActivated(uint256 PoolId)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x06d54e0a57726838da8c34fdda0fbdb13d482c97b37a807ec4bbad9a8fccd09c#eventlog">ActivatePool</a></td>
<td>
    RegistrationPoolActivated: 0x42d6ed1114dfc5ab05c2959fa0a8b1c5a9b1ad8610e05ffe5c0b2f91a9634677 
</td>
</tr>
<tr>
<td align="center"><b>Register</b></td>
<td align="left"><pre>
<b>if (_token != address(0))</b>
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
<b>if (_fee != 0)</b>
       NewFeeAmount(uint256 NewFeeAmount, uint256 OldFeeAmount)
<br>
NewRegistrationPoolCreated(uint256 PoolId, string[] Keys, address Owner, address TokenFee, uint256 Fee)
</pre>
</td>
<td><a href="https://testnet.bscscan.com/tx/0x1423eed0585bd997529a4d7dc18f4274d2402c5e605155b7d4e7a1d72315a257#eventlog">Register</a></td>
<td>
                                0x8be0079c531659141344cd1fd0a4f28419497f9722a3daafe3b4186f6b6457e0
    NewRegistrationPoolCreated: 0x782f7ebdaa9e0aa1d0301632ee71c49f910993a2f17e76934317f1bf924fc12f
</td>
</tr>
<tr>
<td align="center"><b>SetRegisterToken</b></td>
<td align="left"><pre>
<b>if token reserve is 0</b>
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
<b>if token reserve is 0 and FeeToken is not zero</b>
       TransferOut(uint256 Amount, address To, address Token)
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
<b>if token reserve is 0 and FeeToken is zero</b>
       NewFeeToken(address NewFeeToken, address OldFeeToken)</pre>
<td><a href="https://testnet.bscscan.com/tx/0x7464042ff63de66e5c5d7dbe28a58cc74c1aacc54e99e0235180c4ab4cd72bc3#eventlog">SetRegisterToken</a></td>
<td>
    0x2a649a96ed014013ba4748bc2952462a2adb0707fb5a2f30ff1f9041425f168f
</td>
</tr>
<tr>
<td align="center"><b>SetRegisterPrice</b></td>
<td align="left"><pre>
       NewFeeAmount(_amount, Fee)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x416873d8a7c17cd7ff6452bcd39d9dcabeddafcadb40412f8c64ee08c63a364c#eventlog">SetRegisterPrice</a></td>
<td>
    0x9d7f8f903b5290796d6b981141519d69dacf3b8bc9d0a19fabd782e73e886191
</td>
</tr>
<tr>
<td align="center"><b>EditValues</b></td>
<td align="left"><pre>
       SignUpValuesChanged(string[] NewValues, string[] OldValues)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xdb57ba6db9e94d4156a8917b88b1a11f7fe48a46753f647fa4163476c606f9f6#eventlog">EditValues</a></td>
<td>
    SignUpValuesChanged: 0xddd1fdab2242af0e621ea8680f3855447b25a5bd14ec2c60fbc2ca02d7ba9c32
</td>
</tr>
<tr>
<td align="center"><b>WithdrawPoolFee</b></td>
<td align="left"><pre>
<b>if FeeToken is not zero</b>
    TransferOut(uint256 Amount, address To, address Token)
<b> if FeeToken is zero
    Transfer(address indexed from, address indexed to, uint256 value)
</pre>
<td><a href="https://testnet.bscscan.com/tx/0x7c850d75e8e4502b942ded2d65e94f90540372ce0db7fc8f508bcde6e1abf076#eventlog">WithdrawPoolFee</a></td>
<td>
              0xe4d818e6f992efbd60db553f3edce819a199baec79a784b95c89bc8ee86f2584
    Transfer: 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef
</td>
</tr>
<tr>
<td align="center"><b>WithdrawFee</b></td>
<td align="left"><pre>
<b>if FeeToken is not zero</b>
    TransferOut(uint256 Amount, address To, address Token)
<b> if FeeToken is zero
    Transfer(address indexed from, address indexed to, uint256 value)
 </pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x7464042ff63de66e5c5d7dbe28a58cc74c1aacc54e99e0235180c4ab4cd72bc3#eventlog">WithdrawFee</a></td>
<td>
    0x2a649a96ed014013ba4748bc2952462a2adb0707fb5a2f30ff1f9041425f168f
</td>
</tr>
</tbody>
</table>