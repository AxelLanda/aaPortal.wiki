USE [VASA]
GO

/****** Object:  StoredProcedure [dbo].[EstadoCuentaEnc_Previa]    Script Date: 10/12/2018 03:39:31 p.m. ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO
ALTER PROCEDURE [dbo].[EstadoCuentaEnc_Previa] 
  @Pd_fechaCorte  DATETIME
AS
/*************************************************************
 DESCRIPCION: Procedimiento para generar los estados de cuenta
 de tarjeta de creditos de cada corte.

 REVISIONES:
 Ver	Fecha		    Autor			    Descripcion
 ====	==========	============	==========================
 1.0	04/09/2018	mapastora	    Creacion del procedimiento   
*************************************************************/  
BEGIN
  
	DECLARE @AnclaMes numeric(6,0),
		@Ld_fechaCorte DATETIME,
		@Ld_fechaInicioCorte DATETIME,
		@Lv_ano CHAR(2),
		@Lv_mes CHAR(2),
		@Lv_empresa CHAR(2),
		@Lv_cartera CHAR(2),
		@Ln_result INT,
		@Lv_tipoReporte char(1);
  
	SET @AnclaMes = CONVERT(NUMERIC,LEFT(CONVERT(NVARCHAR,@Pd_fechaCorte,112),6));
	SET @Ld_fechaCorte = CONVERT(NVARCHAR,@Pd_fechaCorte,112);
	SET @Ld_fechaInicioCorte  = DATEADD(MONTH, DATEDIFF(MONTH, 0, @Ld_fechaCorte), 0)
	SET @Lv_ano = RIGHT(CONVERT(CHAR(4),YEAR(@Pd_fechaCorte)),2)
	SET @Lv_mes = RIGHT('00' + LTRIM(RTRIM(CONVERT(CHAR(2),MONTH(@Pd_fechaCorte)))),2)
	SET @Lv_empresa = '06'
	SET @Lv_cartera = RIGHT('00' + LTRIM(RTRIM(CONVERT(CHAR(2),DAY(@Pd_fechaCorte)))),2)
	SET @Lv_tipoReporte = 'C';

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Inicio de proceso'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
  
	TRUNCATE TABLE dbo.EstadoCuentaPrevia_Enc;
	TRUNCATE TABLE dbo.EstadoCuentaPrevia_Det;

	DELETE FROM VASA.dbo.EstadoCuentaVista_Enc_fFecha
	WHERE AnclaMes = @AnclaMes and FechaCorte = @Ld_fechaCorte

	DELETE FROM VASA.dbo.EstadoCuentaVista_Det
	WHERE AnclaMes = @AnclaMes and IdLiquidacion IN (SELECT IdLiquidacion FROM VASA.dbo.EstadoCuentaVista_Enc where AnclaMes = @AnclaMes and FechaCorte = @Ld_fechaCorte)

	DELETE FROM VASA.dbo.EstadoCuentaVista_Enc
	WHERE AnclaMes = @AnclaMes and FechaCorte = @Ld_fechaCorte
  
	SET LANGUAGE spanish;

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Inserta en EstadoCuentaPrevia_Enc'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
   
	INSERT INTO dbo.EstadoCuentaPrevia_Enc (
		AnclaMes
		,FechaCorte
		,IdLiquidacion
		,NumeroCuenta
		,Producto
		,GrupoAfinidad
		,nombreMercadeable
		,NombreTitular
		,Correo
		,cc_Correo
		,NumeroTarjeta
		,Periodo
		,SaldoActualUSD
		,PagoMinimoUSD
		,FechaMaximaPago
		,FechaMaximaPagoLetras
		,SaldoAntUSD
		,MonedaLimite
		,LimiteCompra
		,LimiteDisponible
		,MontoExtra
		,SaldoExtra
		,DisponibleExtra
		,cuotasAplicadas
		,TasaInteresUSD
		,SaldoIntra
		,DiasMoraUSD
		,CuotasVencidasUSD
		,EstadoElectronico
		,puntosTotales
		,ahorroAcumuladoUSD
		,ahorroAnioActualUSD
		,tipoReporte
		,region
		,SaldoActualUSD_CF
	)
	SELECT
		@AnclaMes
		,@Ld_fechaCorte
		,A.IdLiquidacion
		,A.numeroCuenta
		,A.Producto
		,A.GrupoAfinidad
		,A.nombreMercadeable
		,A.NombreTitular
		,A.Correo
		,A.cc_correo
		,A.NumeroTarjeta
		,A.Periodo
		,A.SaldoActualUSD
		,A.PagoMinimoUSD
		,A.FechaMaximaPago
		,DATENAME(dw,A.FechaMaximaPago)+', ' + RIGHT('00'+DATENAME(dd,A.FechaMaximaPago),2) + ' '+ LEFT(DATENAME(mm,A.FechaMaximaPago),3)+'. '+ DATENAME(yy,A.FechaMaximaPago) FechaMaximaPagoLetras
		,A.SaldoAntUSD
		,A.MonedaLimite
		,A.LimiteCompra
		,A.LimiteDisponible
		,A.MontoExtra
		,A.SaldoExtra
		,A.DisponibleExtra
		,A.cuotasAplicadas
		,CONVERT(NVARCHAR,A.TasaInteresUSD)+'%'
		,A.SaldoIntra
		,A.DiasMoraUSD
		,A.CuotasVencidasUSD
		,A.EstadoElectronico
		,a.puntosTotales
		,a.ahorroAcumuladoUSD	
		,a.ahorroAnioActualUSD
		,@Lv_tipoReporte tipoReporte
		,A.region
		,A.SaldoActualUSD
	FROM(
		SELECT
			A.ID IdLiquidacion
			,A.NUMUSU numeroCuenta
			,A.DENOCTA NombreTitular
			,B.PRODUCTO Producto
			,B.AFF_GROUP GrupoAfinidad
			,C.nombreMercadeable
			,ISNULL(D.correo,'') Correo
			,ISNULL(D.cc_correo,'') cc_correo
			,vasa.dbo.TarjetaMask(substring(F.numtar_16,1,16),'X',6,6) NumeroTarjeta
			,'Período del '+ CONVERT(NVARCHAR,DATEADD(D,1,A.FECHA_CIERRE_LIQ_ANT),103) + ' al '+ CONVERT(NVARCHAR,A.FECHA_CIERRE_LIQ_ACT,103) Periodo
			,A.SALDO_ACT_USD SaldoActualUSD
			,A.PAGO_MIN_FECHA_LIQ_USD PagoMinimoUSD
			,A.FECHA_VTO_LIQ_ACT FechaMaximaPago
			,A.SALDO_LIQ_ANT_USD SaldoAntUSD
			,A.MDA_LIMCOMP MonedaLimite
			,A.LIMCOMP LimiteCompra
			,(A.LIMCOMP - A.SALDO_ACT_USD) LimiteDisponible
			,ISNULL((SELECT SUM(B.importe_total_plan) FROM VASA.dbo.EXTRAFIN B WHERE A.NUMUSU = B.NUMUSU AND A.FECHA_CIERRE_LIQ_ACT = B.FECHA_CORTE AND B.GROUP_MOVIMIENTO='EXF'),0.00) MontoExtra
			,ISNULL((SELECT SUM(B.importe_liquidar) FROM VASA.dbo.EXTRAFIN B WHERE A.NUMUSU = B.NUMUSU AND A.FECHA_CIERRE_LIQ_ACT = B.FECHA_CORTE AND B.GROUP_MOVIMIENTO='EXF'),0.00) SaldoExtra
			,ISNULL(G.DISPONIBLE_EXTRA,0.00) DisponibleExtra 
			,ISNULL((SELECT SUM(B.importe_liquidado_plan) FROM VASA.dbo.EXTRAFIN B WHERE A.NUMUSU = B.NUMUSU AND A.FECHA_CIERRE_LIQ_ACT = B.FECHA_CORTE AND B.GROUP_MOVIMIENTO='EXF'),0.00) cuotasAplicadas
			,A.TNA_INT_FINANC_CONS_USD TasaInteresUSD
			,ISNULL((SELECT SUM(B.capital_pendiente_liquidar) FROM VASA.dbo.EXTRAFIN B WHERE A.NUMUSU = B.NUMUSU AND A.FECHA_CIERRE_LIQ_ACT = B.FECHA_CORTE AND B.GROUP_MOVIMIENTO='INT'),0.00) SaldoIntra
			,ISNULL(H.TRAMO_MORA_ULT_LIQ_USD ,0) DiasMoraUSD
			,(ISNULL(H.TRAMO_MORA_ULT_LIQ_USD ,0)/30) CuotasVencidasUSD
			,CASE
				WHEN ((A.ESTADO = 19 AND (A.SALDO_ACT_USD <=5)) OR (D.envio_electronico != 'S')) THEN
					'0'
				ELSE
					'1'
			END EstadoElectronico
			,ISNULL(A.PUNTOS_DISPONIBLES,0) puntosTotales
			,ISNULL((SELECT SUM(TOTAL_DESCUENTO) FROM vasa.dbo.descuentos_historicos B WHERE A.NUMUSU = B.numusu ),0.0) ahorroAcumuladoUSD
			,ISNULL((
				SELECT SUM(IMP_USD)*-1 
				FROM VASA.dbo.PCMDET01 DET 
				INNER JOIN VASA.dbo.PCMDET01_L04 DETL04 ON (DET.NUMUSU=DETL04.NUMUSU AND DET.ID=DETL04.ID AND DET.IDF=DETL04.IDF AND DET.IDK=DETL04.IDK)
				WHERE DET.CODOPERACION IN ('996012','996006') 
				AND DET.numusu=A.NUMUSU 
				AND year(DET.FECHA_CORTE)=YEAR(GETDATE()) 
			),0.0) ahorroAnioActualUSD
			,A.COD_PROV_REGION_CORR region
			,SALDO_ACT_USD SaldoActualUSD_CF
		FROM VASA.dbo.PCMCAB01 A
		INNER JOIN VASA.dbo.PCM10ABM_A B ON A.NUMUSU = B.NUMUSU
		INNER JOIN VASA.dbo.CTAS_NRO_SEC_PLASTICO E ON B.NUMUSU = E.NUMUSU
		INNER JOIN VASA.dbo.pcm03abm_a F ON E.NUMUSU = F.NUMUSU AND E.nro_sec_plastico = F.nro_sec_plastico
		LEFT JOIN VASA.dbo.PlanesEstadoCuenta C ON B.PRODUCTO = C.idProducto AND B.AFF_GROUP = C.idGrupoAfinidad AND C.estado = 1
		LEFT JOIN VASA.dbo.maestro_clientes_EC D ON A.NUMUSU = D.numusu
		LEFT JOIN VASA.dbo.CUENTAS_CALIFICACIONES G ON A.NUMUSU = G.NUMUSU
		LEFT JOIN historia.dbo.cuentas_corte H ON A.NUMUSU = H.NUMUSU AND H.FECHA_ULTIMA_LIQ = @Ld_fechaCorte
		WHERE A.FECHA_CIERRE_LIQ_ACT = @Ld_fechaCorte
		AND A.AFF_GROUP NOT IN('0003','0004','0006','0009','0050','0051','0052','0053')
		AND A.ESTADO IN (10,19)
		AND A.MODELO NOT IN(600,700,800,900) 
	) A
	WHERE A.DiasMoraUSD <= 90

	IF (SELECT COUNT(*) FROM dbo.EstadoCuentaPrevia_Enc) = 0
	BEGIN
		PRINT 'NO HAY REGISTROS PARA ESTE CICLO'
		RETURN (0)
	END 

	UPDATE dbo.EstadoCuentaPrevia_Enc
	SET ahorroAcumuladoUSD = ahorroAcumuladoUSD + ahorroAnioActualUSD

	--Cambio a Peticion de Edgardo Bannechy
    UPDATE vasa.dbo.EstadoCuentaPrevia_Enc 
	SET SaldoActualUSD_CF =  SaldoActualUSD + ISNULL(SaldoIntra,0)

	UPDATE vasa.dbo.EstadoCuentaPrevia_Enc 
	SET LimiteDisponible = LimiteDisponible - SaldoIntra 
    
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Inserta en EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
    
	INSERT INTO dbo.EstadoCuentaPrevia_Det (
		AnclaMes
		,IdLiquidacion
		,NumeroCuenta
		,MovFecha
		,MovHora
		,MovGrupo
		,CodigoOperacion
		,MovDescripcion
		,Comprobante
		,MontoUSD
		,idTipo
		,nombreAgrupamiento
		,nombreAgrupamientoMov
		,orden
		,ordenMov
		,tipoReporte
	) 
	SELECT
		@AnclaMes
		,DET.IDF
		,DET.NumeroCuenta
		,DET.MovFecha
		,DET.MovHora
		,DET.MovGrupo
		,DET.CodigoOperacion
		,CASE
			WHEN DETL01.REF01 IS NOT NULL THEN
				DETL01.REF01	
			WHEN DETL02.REF02 IS NOT NULL THEN
				DETL02.REF02
			WHEN DETL03.REF03 IS NOT NULL THEN
				DETL03.REF03
			WHEN DETL04.REF04 IS NOT NULL THEN
				RIGHT(DETL04.REF04,38)
			ELSE
				''	 
		END MovDescripcion
		,ISNULL(DETL02.NUM_COMP,'') Comprobante
		,ISNULL(DETL01.IMP_USD, ISNULL(DETL02.IMP_USD,ISNULL(DETL03.IMP_USD,ISNULL(DETL04.IMP_USD,0.00)))) MontoUSD
		,OperAgrup.idTipo
		,tipoAgrup.signo+' '+tipoAgrup.nombre nombreAgrupamiento
		,CASE
			WHEN OperAgrup.idTipo = 5 THEN
				CASE
					WHEN DET.grupoAfinidad = '0122' THEN
						UPPER(tipoAgrup.signo+' TOTAL DE PRÉSTAMO NO. '+det.NombreTitular+' '+tipoAgrup.nombreMov+' '+det.nombreTarjeta)
					WHEN det.nombreTarjeta IS NULL THEN
						UPPER(tipoAgrup.signo+' TOTAL DE '+tipoAgrup.nombreMov)
					ELSE
						UPPER(tipoAgrup.signo+' TOTAL DE TARJETA '+det.numeroTarjeta+' '+tipoAgrup.nombreMov+' '+det.nombreTarjeta)
				END
			ELSE
				UPPER(tipoAgrup.signo+' TOTAL DE '+tipoAgrup.nombreMov) 
		END nombreAgrupamientoMov
		,tipoAgrup.orden
		,tipoAgrup.ordenMov
		,@Lv_tipoReporte
	FROM (
		SELECT 
			DET.ID,
			DET.IDF,
			DET.IDK,
			DET.NUMUSU NumeroCuenta,   
			DET.MOV_FECHA MovFecha,  
			RIGHT('00' + RTRIM(LTRIM(CONVERT(CHAR(2),DET.TRAN_HORA))),2) + ':' + RIGHT('00' + RTRIM(LTRIM(CONVERT(CHAR(2),DET.TRAN_MIN))),2) MovHora,
			CASE
				WHEN DET.CUT_RELACIONADO IS NULL THEN
					DET.CUT
				ELSE
					DET.CUT_RELACIONADO
			END CutRelacionado,    
			DET.MARCA_MOV_LOCAL MarcaMovLocal,
			DET.NRO_REGISTRO NumeroRegistro,
			DET.COD_PAIS_ORIGEN CodigoPaisOrigen,
			DET.MOV_GRUPO MovGrupo,
			DET.CODOPERACION CodigoOperacion,
			CONVERT(VARCHAR(10), @Ld_fechaCorte, 120) FechaCorte,
			c.nombreTitular,
			vasa.dbo.TarjetaMask(substring(det.NUMTAR,1,16),'X',6,6) numeroTarjeta,
			RIGHT(b.APYNOMTAR,LEN(b.APYNOMTAR)-CHARINDEX ('/',b.APYNOMTAR,1)) + ' ' + LEFT(b.APYNOMTAR,CHARINDEX ('/',b.APYNOMTAR,1)-1) nombreTarjeta,
			DET.AFF_GROUP grupoAfinidad
		FROM VASA..PCMDET01  DET WITH(NOLOCK)
		LEFT JOIN VASA..PCM03ABM_A B WITH(NOLOCK) ON DET.NUMUSU = B.NUMUSU AND DET.NUMTAR = B.numtar_16
		INNER JOIN VASA.dbo.EstadoCuentaPrevia_Enc C ON DET.NUMUSU = C.NumeroCuenta AND FechaCorte = @Ld_fechaCorte
		WHERE DET.IDF IN (select DISTINCT IdLiquidacion from VASA.dbo.EstadoCuentaPrevia_Enc WHERE FechaCorte = @Ld_fechaCorte)
		AND DET.NUMUSU IN (select NumeroCuenta from VASA.dbo.EstadoCuentaPrevia_Enc WHERE FechaCorte = @Ld_fechaCorte)
	) DET
	LEFT JOIN VASA.dbo.OperacionesAgrupamientoEstadoCuenta OperAgrup ON DET.CodigoOperacion = OperAgrup.codigoOperacion
	LEFT JOIN VASA.dbo.TiposAgrupamientoEstadoCuenta tipoAgrup ON OperAgrup.idTipo = tipoAgrup.idTipo AND tipoAgrup.estado = 1
	LEFT JOIN VASA..PCMDET01_L01 DETL01 ON DET.ID = DETL01.ID AND DET.IDF = DETL01.IDF AND DET.IDK = DETL01.IDK --Pagod
	LEFT JOIN VASA..PCMDET01_L02 DETL02 ON DET.ID = DETL02.ID AND DET.IDF = DETL02.IDF AND DET.IDK = DETL02.IDK --Compras
	LEFT JOIN VASA..PCMDET01_L03 DETL03 ON DET.ID = DETL03.ID AND DET.IDF = DETL03.IDF AND DET.IDK = DETL03.IDK --Totales Subgrupo Tarjeta
	LEFT JOIN VASA..PCMDET01_L04 DETL04 ON DET.ID = DETL04.ID AND DET.IDF = DETL04.IDF AND DET.IDK = DETL04.IDK --TotalIntereses
	WHERE DET.NumeroRegistro NOT IN(3,10,19)

	SELECT NumeroCuenta,SUM(MontoUSD) AS M_TRANS_D
	into #temp_int_antic_usd
	FROM dbo.EstadoCuentaPrevia_Det
	WHERE CodigoOperacion in ('991152', '991055')
	AND MontoUSD>0
	GROUP BY NumeroCuenta

	UPDATE dbo.EstadoCuentaPrevia_Det
	SET MontoUSD = det.MontoUSD + temp.M_TRANS_D
	FROM dbo.EstadoCuentaPrevia_Det det, #temp_int_antic_usd temp
	WHERE det.CodigoOperacion ='991052'
	AND det.MontoUSD>0
	AND det.NumeroCuenta = temp.NumeroCuenta

	drop table #temp_int_antic_usd

	DELETE FROM dbo.EstadoCuentaPrevia_Det
	WHERE CodigoOperacion IN('991152', '991055')

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Eliminar EstadoCuentaPrevia_Enc sin EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	DELETE FROM dbo.EstadoCuentaPrevia_Enc
	WHERE NumeroCuenta NOT IN (SELECT NumeroCuenta FROM dbo.EstadoCuentaPrevia_Det WHERE AnclaMes = @AnclaMes)
						
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento EstadoCuentaEnc_Vista'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
	
	EXEC [dbo].[EstadoCuentaEnc_Vista]  @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento GeneracionCorreoEstadoCuenta'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	EXEC [dbo].[GeneracionCorreoEstadoCuenta] @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END 

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar procedimiento GeneracionControlSubscripcionesEstadoCuenta'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	EXEC [dbo].[GeneracionControlSubscripcionesEstadoCuenta] @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END 

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Ejecutar MigracionDatosEstadoCuenta'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------   

	EXEC [dbo].[MigracionDatosEstadoCuenta] @Ld_fechaCorte;

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaNuevo'
	,'EstadoCuentaEnc_Previa'
	,'Termino proceso EstadoCuentaEnc_Previa'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------   
  
END;
GO
