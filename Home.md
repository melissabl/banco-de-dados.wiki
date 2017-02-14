using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using melvichat.Entidade;


namespace melvichat.Entidade
{
    public partial class Cadastro : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
        }
             protected void BotaoCadastrar_Click(object sender, EventArgs e)
        {
            Usuario usuario = new Usuario();
            usuario.Nome = TxtNome.Text;
            usuario.Email = TxtEmail.Text;
            usuario.Senha = TxtSenha.Text;
            usuario.Confsenha = TxtConfsenha.Text;
        }
    }
}

<%@ Page Language="C#" AutoEventWireup="true" CodeBehind="Cadastro.aspx.cs" Inherits="melvichat.Entidade.Cadastro" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head id="Head1" runat="server">
    <title>MelVi Chat - Cadastro</title>
    <link type="text/css" rel="stylesheet" href="estilo.css"/>
</head>
<body>
    <form id="form1" runat="server">

     <div id="cadastro">        
        <h1 id="textocadastro"> MelVi Chat</h1>         
        <table>     
            <tr>
                <td>Nome</td>
            <tr>
                <td><asp:TextBox ID="TxtNome" runat="server"></asp:TextBox></td>
            <tr />
            </tr>
            <tr>
                <td>Email</td>
            </tr>
                <td><asp:TextBox ID="TxtEmail" runat="server"></asp:TextBox></td>
            <tr />
            </tr>
            <tr>
                <td>Senha</td>
            <tr>
                <td><asp:TextBox ID="TxtSenha" runat="server"></asp:TextBox></td>
            <tr />
            </tr>
            <tr>
                <td class="auto-style1" >Confirmar Senha</td>
            </tr>
                <td class="auto-style1"> <asp:TextBox ID="TxtConfsenha" runat="server"></asp:TextBox></td> 
            <td />
            </tr>
            <tr>
                <td></td>
                <asp:Button ID="Botao" runat="server" Text="Cadastrar" />
            </tr>
            </table>
</div>

    </form>
</body></html>


#cadastro {
        height:726px;
        right:10%;
        width:436px;
        position:fixed;
/*        left:69.8%;*/
		top:0%;
/*
		margin-right:400px;
		margin-top:30px;
*/
        font-family:'Georgia';
        font-size:20px;
        background-color:aliceblue;
}

#textocadastro {
/*      background-color:aliceblue;
        height:65px;
        width:500px;
*/
        font-size:50px;
        position:fixed;
/*      left:18%;
		top:0%;*/
        font-family:Georgia';
}
