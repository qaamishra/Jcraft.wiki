Welcome to the Jcraft wiki!
package commons;

import com.jcraft.jsch.ChannelShell;
import com.jcraft.jsch.JSchException;
import com.jcraft.jsch.Session;
import com.jcraft.jsch.SftpException;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

public class ShellRunner {

    public String runBatchScriptInLinux(String host, String uname, String pwd) throws JSchException, IOException, SftpException, InterruptedException {


        String CompleteOutput = "";
        Session session = JcraftSession.getJcraftSession(host, uname, pwd);
        session.connect();

        ChannelShell shell = (ChannelShell) session.openChannel("shell");
        shell.connect();
        shell.setInputStream(null);
        shell.setOutputStream(null);
        InputStream io = shell.getInputStream();
        OutputStream output = shell.getOutputStream();


        //Thread.sleep is important here as the getbytes will take time to fetch the bytes ,if you dont add this will skip the other commands below the first one.
        output.write(("sesudo root\n").getBytes());
        output.flush();
        Thread.sleep(2000);
        output.write((pwd.trim() + "\n").getBytes());
        output.flush();
        Thread.sleep(2000);
        output.write(("cd /parent_dir/java/bin\n").getBytes());
        output.flush();
        Thread.sleep(2000);
        output.write(("sh myjob.sh\n").getBytes());
        output.flush();

        byte[] bytes = new byte[1024];

        while (true) {
            while (io.available() > 0) {

                int i = io.read(bytes, 0, 1024);

                if (i < 0) break;

                String batchOutput = new String(bytes, 0, i);
                CompleteOutput = CompleteOutput + batchOutput;

            }//while
			//Closing when IO is not available
            if ((io.available() > 0) == false) {
                shell.disconnect();
                break;
            }
        }

        session.disconnect();

        return CompleteOutput;
    }
}

=============
Exception in thread "main" com.jcraft.jsch.JSchException: failed to send channel request
To resolve above 
//Goto /etc/ssh/sshd_config
Comment rest other : # override default of no subsystems
update to : Subsystem	sftp	internal-sftp
public void sendFileToLinuxDevBoxOnly(String host,String uname,String pwd,String fileToPush,String linuxDestination) throws IOException, JSchException, SftpException {

        String CompleteOutput = "";
        Session session = JcraftSession.getJcraftSession(host, uname, pwd);
        session.connect();

        Channel channel = session.openChannel("sftp");
        channel.connect();

        String copyFrom = fileToPush;
        String copyTo = linuxDestination;

        //ChannelDirectTCPIP channelDirectTCPIP=(ChannelDirectTCPIP) channel;
        //channelDirectTCPIP.setOutputStream();
        ChannelSftp sftpChannel = (ChannelSftp) channel;
        sftpChannel.put(copyFrom,copyTo);


        System.out.println("Exit Status for file push" +sftpChannel.getExitStatus());
        sftpChannel.exit();


    }