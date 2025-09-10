programa {
  funcao inicio() {
    inteiro matriz [3][3] 
    inteiro soma
  
    para (inteiro lin = 0; lin < 3; lin++){
      para (inteiro col = 0; col <3; col++){
        escreva("\n linha: " , lin+1, " coluna: ", col+1)
        leia(matriz[lin][col])
      }
    }
    soma=0
    para (inteiro lin = 0; lin < 3; lin++){
      escreva("\n| ")
      para (inteiro col = 0; col <3; col++){
        escreva(matriz[lin][col], " | ")
        soma=soma+matriz[lin][col]
  
      }
    } 
    escreva("A soma da matriz é: ", soma)
  }
}
